# 1. 访问地址
地址为：wss://www.bao.top/vct-ws/webSocket  

# 2. 心跳
WebSocket API 支持双向心跳，无论是 Server 还是 Client 都可以发起 ping message，对方返回 pong message。
```
WebSocket Server 发送心跳：
```
{"ping": 18212558000}
WebSocket Client 应该返回：
```
{"pong": 18212558000}
```
注：返回的数据里面的 "pong" 的值为收到的 "ping" 的值 注：WebSocket Client 和 WebSocket Server 建立连接之后，WebSocket Server 每隔 5s（这个频率可能会变化） 会向 WebSocket Client 发起一次心跳，WebSocket Client 忽略心跳1次后，WebSocket Server 将会主动断开连接。

WebSocket Client 发送心跳：
```
{"ping": 18212553000}
```
注：发送的 message 里面，"ping" 的值必须为 Long 类型 ;

WebSocket Server 会返回：
```
{"pong": 18212553000}
```
注：返回的数据里面的 "pong" 的值为收到的 "ping" 的值

# 3.topic 格式
订阅数据和请求数据都要使用topic ，topic 的语法如下：

|topic类型|topic语法|描述|
|:-:|:-:|:-:|
|KLine	  |market.$symbol.kline.$period	$period |可选值：{ 1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1mon }|
|Market<br>Depth|market.$symbol.depth.$type	|$type 可选值：{ step0, step1, step2, step3, step4, step5 } （合并深度0-5）；step0时，不合并深度|
|Trade Detail|market.$symbol.trade.detail|

* $symbol 为币种，可选值： {ethbtc, ltcbtc, etcbtc, bchbtc......}
* 用户选择“合并深度”时，一定报价精度内的市场挂单将予以合并显示。合并深度仅改变显示方式，不改变实际成交价格。

# 4. 请求数据(req/rep)
请求数据，仅返回一次数据

请求数据的格式
```
{
  "req": "topic to req",
  "id": "id generate by client"
}
```
"req" 的值为 topic ，请参考 "3. topic格式" 的 topic 格式
正确请求数据的例子
```
{
  "req": "market.btcusdt.kline.1min",
  "id": "id10"
}
```
# 5. 订阅数据(sub/pub)
订阅数据的格式
成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：
```
{
  "sub": "topic to sub",
  "id": "id generate by client"
}
```
正确订阅的例子 
```
{
  "sub": "market.btcusdt.kline.1min",
  "id": "id1"
}
```
"sub" 的值为 topic ，请参考 "3. topic格式" 的 topic 格式
 
