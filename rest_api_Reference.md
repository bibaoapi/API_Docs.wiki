API Reference
GET /vct-ws/api/bibi/KLine_req 获取K线数据

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
|symbol     |true 	|string |交易对 	   | |btcusdt,bchusdt,ltcusdt...|
|resolution |true 	|string |K线类型    | |1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1mon|
|from       |false 	|long   |开始时间[非必填] |	 |当前时间  |
|to         |false 	|long   |结束时间[非必填] |        |         |

响应数据:

|参数名称|是否必须|数据类型|描述|取值范围|
|:-:   |:-:     |:-:   |:-: |:-:| 
|code  |true    |string|请求处理结果| 200:成功;300:参数异常;500:服务器异常;|

data 说明:
```
"data": [
{
    "id": K线id,
    "amount": 成交量,
    "count": 成交笔数,
    "open": 开盘价,
    "close": 收盘价,当K线为最晚的一根时，是最新成交价
    "low": 最低价,
    "high": 最高价,
    "vol": 成交额, 即 sum(每一笔成交价 * 该笔的成交量)
  }
]
```
请求响应示例:

GET /vct-ws/api/bibi/KLine_req?symbol=btcusdt&resolution=1min
```
{
  "data": {
    "data": [ 
      {
        "high": 7420.34,
        "amount": 0,
        "vol": 0,
        "low": 7420.34,
        "count": 0,
        "id": 1527318060,
        "close": 7420.34,
        "open": 7420.34
      },
      {
        "high": 7420.34,
        "amount": 0,
        "vol": 0,
        "low": 7420.34,
        "count": 0,
        "id": 1527318120,
        "close": 7420.34,
        "open": 7420.34
      }
    ]
  },
  "msg": "操作成功",
  "code": "0000",
  "err": ""
}
```

GET /vct-ws/api/bibi/tradeDepth_req获取 Market Depth 数据

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
|symbol     |true 	|string |交易对 	   | |btcusdt,bchusdt,ltcusdt...|

