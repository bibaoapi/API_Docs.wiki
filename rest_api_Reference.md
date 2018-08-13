# API Reference

<h1><strong>公共API</strong></h1>

### GET /vct-ws/api/bibi/KLine_req 获取K线数据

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
	"data": [{
		"high": 6100.000000000000000000,
		"amount": 0,
		"vol": 0,
		"low": 6100.000000000000000000,
		"count": 0,
		"id": 1530172560,
		"close": 6100.000000000000000000,
		"open": 6100.000000000000000000
	}],
	"msg": "操作成功",
	"code": "0000",
	"err": ""
}
```

### GET /vct-ws/api/bibi/tradeDepth_req获取 Market Depth 数据

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
|symbol     |true 	|string |交易对 	   | |btcusdt,bchusdt,ltcusdt...|

响应数据:

|参数名称|是否必须|数据类型|描述|取值范围|
|:-:   |:-:     |:-:   |:-: |:-:| 
|code  |true    |string|请求处理结果| 200:成功;300:参数异常;500:服务器异常;|

说明:
```
    "asks": [
          [卖1价,卖1量]
          [卖2价,卖2量]
     "bids": [
          [买1价,买1量]
          [买2价,买2量]
```
请求响应示例:
GET /vct-ws/api/bibi/tradeDepth_req?symbol=btcusdt
```
{
	"data": {
		"asks": [
			[7000.00000000000000000000, 2.20800000000000000000]
		],
		"bids": [
			[7100.00000000000000000000, 0.01000000000000000000]
		],
		"version": "7140053113",
		"ts": 1527219994815
	},
	"msg": "操作成功",
	"code": "0000",
	"err": ""
}
```
### GET /vct-ws/api/bibi/tradeDetail_req获取 Market Detail数据

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
|symbol     |true 	|string |交易对 	   | |btcusdt,bchusdt,ltcusdt...|

响应数据:

|参数名称|是否必须|数据类型|描述|取值范围|
|:-:   |:-:     |:-:   |:-: |:-:| 
|code  |true    |string|请求处理结果| 200:成功;300:参数异常;500:服务器异常;|

说明:
```
      "price":     成交价, 
      "amount":    成交量,
      "direction": 成交方向,
      "tradeId":   成交ID,
      "ts":        时间戳 
```
请求响应示例:
GET /vct-ws/api/bibi/tradeDetail_req?symbol=btcusdt
```
{
	"data": [{
		"amount": 0.00100000,
		"price": 7000.00000000000000000000,
		"id": 1256,
		"direction": "sell",
		"ts": 1.527219345E12
	}, {
		"amount": 0.00100000,
		"price": 7000.00000000000000000000,
		"id": 1257,
		"direction": "sell",
		"ts": 1.526954597E12
	}, {
		"amount": 0.00100000,
		"price": 0.80000000000000000000,
		"id": 1295,
		"direction": "sell",
		"ts": 1.527131458E12
	}],
	"msg": "操作成功",
	"code": "0000",
	"err": ""
}
``` 
### GET /vct-ws/api/bibi/tradeDetail_req 获取 Market Detail 24小时成交量数据

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
|symbol     |true 	|string |交易对 	   | |btcusdt,bchusdt,ltcusdt...|

响应数据:

|参数名称|是否必须|数据类型|描述|取值范围|
|:-:   |:-:     |:-:   |:-: |:-:| 
|code  |true    |string|请求处理结果| 200:成功;300:参数异常;500:服务器异常;|
 
请求响应示例:
GET /vct-ws/api/bibi/dayHistory_req?symbol=btcusdt
```
{
  "data": {
    "high": "6345.10000000000000000000",
    "amount": "0.01570000",
    "vol": "99.6180700000000000000000000000",
    "low": "6345.10000000000000000000",
    "count": "1",
    "id": 11013573805,
    "version": 11013573805,
    "close": "6345.10000000000000000000",
    "open": "6345.10000000000000000000"
  },
  "msg": "操作成功",
  "code": "0000",
  "err": ""
}
```
<h1><strong>需要通过平台授权API</strong></h1>

### GET vct-lh/api/coin/cointransaction 添加委托订单

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
| coin_name|true 	|string |交易货币名称| | soc、mgxt...|
| quote_name|true 	|string |报价货币名称| | usdt、btc、eth、ht|
| order_type|true 	|string |订单类型| |1买入，2卖出 |
| price_style|true 	|string |买入类型| |1限价，2市价 |
| coin_num|true 	|string |交易数量| | |
| quote_num|true 	|string |报价金额（单价）| | |
| token|true 	|string |token| | |
| sign|true 	|string |签名| | |


响应数据:

|参数名称|是否必须|数据类型|描述|取值范围|
|:-:   |:-:     |:-:   |:-: |:-:| 
|code  |true    |string|请求结果编码（0000为成功，其余均为失败）| 0000:成功;500:服务器异常;其他code异常信息参考返回信息err|
|data  |false   |string|请求结果（JSON格式字符串）| |
|msg   |false   |string|请求成功返回信息| |
|err   |false   |string|请求失败返回信息| |
 
请求响应示例:
GET /vct-lh/api/coin/cointransaction?coin_name=soc&quote_name=usdt&order_type=1&price_style=1&coin_num=0.001&quote_num=0.0310&token=XXXXXXXXX&sign=XXXXXXXX
```
{
  "data": 1,
  "msg": "委托成功，请耐心等待撮合！！",
  "code": "0000",
  "err": ""
}
```


