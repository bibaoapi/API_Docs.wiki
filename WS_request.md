1. 访问地址
地址为：wss://www.bao.top/vct-ws/webSocket  

2. 心跳
WebSocket API 支持双向心跳，无论是 Server 还是 Client 都可以发起 ping message，对方返回 pong message。

WebSocket Server 发送心跳：

{"ping": 18212558000}
WebSocket Client 应该返回：

 {"pong": 18212558000}
注：返回的数据里面的 "pong" 的值为收到的 "ping" 的值 注：WebSocket Client 和 WebSocket Server 建立连接之后，WebSocket Server 每隔 5s（这个频率可能会变化） 会向 WebSocket Client 发起一次心跳，WebSocket Client 忽略心跳1次后，WebSocket Server 将会主动断开连接。

WebSocket Client 发送心跳：

{"ping": 18212553000}
注：发送的 message 里面，"ping" 的值必须为 Long 类型 ;

WebSocket Server 会返回：

{"pong": 18212553000}
注：返回的数据里面的 "pong" 的值为收到的 "ping" 的值