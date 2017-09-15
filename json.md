# encoding/json

json包使用go的反射(reflect)机制, 使得我们可以很方便的反序列化一个struct:

```go
b := `{
    "n": 123213,
    "s": "foobar",
    "list": [
        {"name":"foo", "id": 1},
        {"name":"bar", "id": 2}
    ]
}`
v := struct {
    N int64 `json:"n"`
    S string `json:"s"`
    List []struct{
        Name string `json:"name"`
        ID int `json:"id"`
    } `json:"array"`
}{}
json.Unmarshal(data, &v)
```

json支持go的大部分基础类型:
GO <-> JSON
string <-> string
number <-> int*, uint*, float64, int64, uint64
array <-> []interface{} or slice or array
object <-> map[string]interface{} or struct 

## json.Marshaler/Unmarshaler

json包有一个比较严格的限制, 如果类型不匹配, Unmarshal就会失败;
有时候由于各种(客户端的问题, 历史遗留问题), 或者数据类型不够严谨, 会导致失败:


比如我们想传递一个超时时间, 不能传递time.Duration, 只能传递一个整形, 再做转换:
```go
b := `{
    "timeout": 30
}`
v := struct {
    Timeout int64 `json:"timeout"`
    TimeoutDuration
}{}
if err := json.Unmarshal(data, &v); err == nil {
    v.TimeoutDuration = time.Duration(v.Timeout) * time.Second
}
```

一个更加灵活的方案是: 定义一个新的数据类型, 并且实现json.Marshaler和json.Unmarshaler接口
就可以实现自定义的序列化和反序列化过程, 省去很多重复代码:

```go
type DurationString struct {
    time.Duration 
}

func (d *DurationString) UnmarshalJSON(p []byte) (error) {
    var s string 
    if err := json.Unmarshal(p, &s); err != nil {
        return err
    } else if err := d.Duration.Parse(s); err != nil {
        return err
    } else {
        return nil
    }
}

type DurationSeconds struct {
    time.Duration 
}

func (d *DurationSeconds) UnmarshalJSON(p []byte) (error) {
    var i int64 
    if err := json.Unmarshal(p, &i); err != nil {
        return err
    } else {
        d.Duration = time.Duration(i) * time.Second
        return nil
    }
}

v := struct {
    Timeout1 DurationString `json:"timeout1"`
    Timeout2 DurationSeconds `json:"timeout2"`
}{}
b := []byte(`{
    "timeout1": "10s",
    "timeout2: 20
}`)
if err := json.Marshal(b, &v); err == nil {
    fmt.Println("timeout1:", v.Timeout1.Seconds())
    fmt.Println("timeout2:", v.Timeout2.Seconds())
}
```

* DurationSeconds实现了把整数换算成秒
* DurationString则更进一步: 可以把string解析成duration, 这样使得数据更具有可读性

当然可以更近一步, 把DurationString和DurationSeconds合并为一种数据类型:

```go
type JSONDuration struct {
    time.Duration
}

func (d *JSONDuration) MarshalJSON() ([]byte, error) {
    //默认作为string做处理
    s := d.Duration.String()
    return json.Marshal(s)
}

func (d *JSONDuration) UnmarshalJSON(p []byte) (error) {
    var v interface{}
    if err := json.Unmarshal(p, &v); err != nil {
        return err
    }

    switch val := v.(type) {
        case string:
            if err := d.Duration.Parse(val); err != nil {
                return err
            }
        case float64:   //json没有integer, 所有数字都是float64
            i := time.Duration(val)
            d.Duration = time.Duration(i) * time.Second //不带单位的情况下, 默认单位是秒
            return nil
        default:
            return &json.UnsupportedTypeError{reflect.TypeOf(v)}
    }
}

```

# json.RawMessage

json.Unmarshal, 需要传递一个确定的数据结构; 但是某些情况, 数据结构是可变的;

比如我们制定了一套JSON RPC, 希望传递一个通用的Message, 根据Type的不同, Payload有不同的定义:

```go
type Message struct {
    Type string `json:"type"`
    Payload string `json:"payload"`
}
```

要实现这个效果, 一个粗糙的解决方案是把payload序列化一次, 放到Payload里面去:

```go
var err error
var msg Message{}

if json.Unmarshal(b, msg); err == nil {
    switch msg.Type {
        case "open":
            var openMessage OpenMessage
            err = json.Unmarshal([]byte(msg.Payload), &openMessage)
        case "close":
            var closeMessage CloseMessage
            err = json.Unmarshal([]byte(msg.Payload), &closeMessage)
        default:
            err = fmt.Errorf("unknown message type:%s", msg.Type)
    }
}
```

这段代码有几个问题: 
1. string和[]byte转换, 会产生一次内存拷贝
2. Payload不能定义为[]byte, json包认为[]byte是一个经过base64编码的字符串, 这样会产生额外的编码消耗
3. 客户端(如js)构造请求的时候, 会略显麻烦: 
```js
sendRequest({
    type: "open", 
    payload: JSON.stringify({'filename': 'xxx'})
});
```

你可能会想到把Payload定义为interface{}, 但是那样子payload的解析反而变得复杂了;


一个更加灵活的方案是使用json.RawMessage, 先看看json.RawMessage的定义:

```go
type RawMessage []byte
```

序列化的时候: json.RawMessage不会进行base64编码, 而是输出原始的字节;

反序列化的时候: json.RawMessage保留了原始的json数据, 可以进行二次处
理;

正是我们要的效果, 现在可以开始优化我们的代码了:


```go
type Message struct {
    Type string `json:"type"`
    Payload json.RawMessage `json:"payload"`
}

var err error
var msg Message{}

if json.Unmarshal(b, msg); err == nil {
    switch msg.Type {
        case "open":
            var openMessage OpenMessage
            err = json.Unmarshal(msg.Payload, &openMessage)
        case "close":
            var closeMessage CloseMessage
            err = json.Unmarshal(msg.Payload, &closeMessage)
        default:
            err = fmt.Errorf("unknown message type:%s", msg.Type)
    }
}
```

同样, 客户端的代码也变得简洁了:
```js
sendRequest({
    type: "open", 
    payload: {'filename': 'xxx'}
});
```





