# API Reference

<h1><strong>公共API</strong></h1>

### GET /vct-ws/api/bibi/KLine_req 获取K线数据

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
|symbol     |true 	|string |交易对 	   | |btcusdt,bchusdt,ltcusdt...|
|resolution |true 	|string |K线类型    | |1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1mon|

<!-- 注释掉
|from       |false 	|long   |开始时间[非必填] |	 |当前时间  |
|to         |false 	|long   |结束时间[非必填] |        |         | -->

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

### GET /vct-lh/api/coin/cointransaction 添加委托订单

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
### GET /vct-lh/api/coin/coinorderback 取消委托订单

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
| order_id|true 	|string |订单ID| | |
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
GET /vct-lh/api/coin/coinorderback?order_id=1&token=XXXXXXXXX&sign=XXXXXXXX
```
{
  "data": 1,
  "msg": "取消成功",
  "code": "0000",
  "err": ""
}
```
### GET  /vct-lh/api/coin/coinorder 委托订单列表

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
| coin_name|true 	|string |交易货币名称| | soc、mgxt...|
| quote_name|true 	|string |报价货币名称| | usdt、btc、eth、ht|
| order_type|true 	|string |订单类型| |1买入，2卖出 |
| order_status|true 	|string |挂单状态 | |1.委托挂单 2交易成交 3取消委托|
| page_num|true 	|string |当前页数（从1开始）| | |
| page_size|true 	|string |每页条数| | |
| token|true 	|string |token| | |
| sign|true 	|string |签名| | | 

响应数据:

|参数名称|是否必须|数据类型|描述|取值范围|
|:-:   |:-:     |:-:   |:-: |:-:| 
|code  |true    |string|请求结果编码（0000为成功，其余均为失败）| 0000:成功;500:服务器异常;其他code异常信息参考返回信息err|
|data  |false   |string|请求结果（JSON格式字符串）| |
|msg   |false   |string|请求成功返回信息| |
|err   |false   |string|请求失败返回信息| |
|total   |true    |string|总数| |
|pages   |true    |string|总页数| |
|size   |true    |string|list长度| |
|pageNum   |true    |string|第几页，从1开始| |
|pageSize   |true    |string|每页条数| |
|coin_name|true 	|string |交易货币名称| soc、mgxt...|
|quote_name|true 	|string |报价货币名称| usdt、btc、eth、ht|
|coin_num|true 	|string |交易数量| |
|quote_num|true 	|string |报价金额（单价）| |
|order_type|true 	|string |订单类型|1买入，2卖出 |
|price_style|true 	|string |买入类型|1限价，2市价 |
|order_status|true 	|string |挂单状态 |1.委托挂单 2交易成交 3取消委托|
|order_id   |false   |string||委托订单ID |
|salenumber   |false   |string||已交易数量 |
|create_time   |false   |string||创建时间、挂单时间 |  

请求响应示例:
GET /vct-lh/api/coin/coinorder?coin_name=soc&quote_name=usdt&order_status=3&order_type=1&page_size=1&page_num=2&token=XXXXXXXXX&sign=XXXXXXXX
```
{
  "data": {
    "pageination": {
      "total": 2,
      "pages": 1,
      "size": 2,
      "pageSize": 2,
      "pageNum": 1
    },
    "list": [
      {
        "quote_name": "usdt",
        "order_status": 3,
        "coin_name": "soc",
        "quote_num": 0.031,
        "create_time": "2018-08-13 14:28:30",
        "coin_num": 0.001,
        "salenumber": 0,
        "order_id": 3,
        "order_type": 1,
        "price_style": 1
      },
      {
        "quote_name": "usdt",
        "order_status": 3,
        "coin_name": "soc",
        "quote_num": 0.02,
        "create_time": "2018-08-10 18:26:06",
        "coin_num": 0.001,
        "salenumber": 0,
        "order_id": 1,
        "order_type": 1,
        "price_style": 1
      }
    ]
  },
  "msg": "操作成功",
  "code": "0000",
  "err": ""
}
```
### GET  /vct-lh/api/coin/orderDetail 获取订单详情

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:|
|order_id   |false   |string| | |委托订单ID |
|order_type|true    |string | |订单类型|1买入，2卖出 |
|token |true 	|string |token| | |
|sign |true 	|string |签名| | | 

响应数据:

|参数名称|是否必须|数据类型|描述|取值范围|
|:-:   |:-:     |:-:   |:-: |:-:| 
|code  |true    |string|请求结果编码（0000为成功，其余均为失败）| 0000:成功;500:服务器异常;其他code异常信息参考返回信息err|
|data  |false   |string|请求结果（JSON格式字符串）| |
|msg   |false   |string|请求成功返回信息| |
|err   |false   |string|请求失败返回信息| |
|coin_name|false   |string |交易货币名称| soc、mgxt...|  
|coin_rate |false   |string |买入/卖出币种手续费率 | | 
|coin_rate_num |false   |string |交易（买入/卖出）手续费 | | 
|coin_type |false   |string |交易（买入/卖出）币种编号 | | 
|coin_num |false   |string |交易（买入/卖出）数量 | |
|quote_total |false   |string |报价币种总价（数） | | 
|quote_name|false   |string |报价货币名称| usdt、btc、eth、ht|  
|quote_type |false   |string |报价币种编号 | | 
|quote_rate |false   |string |交易币种手续费率 | | 
|quote_rate_num |false   |string |交易币种手续费 | |  
|quote_unit |false   |string |报价币种单价 | |  
|order_no |false   |string |订单号 | | 
|order_id |false   |string |撮合订单ID | | 
|create_time |false   |string |创建时间 | | 

请求响应示例:
GET /vct-lh/api/coin/orderDetail?order_type=1&order_id=180847&token=XXXXXXXXX&sign=XXXXXXXX
```
{
  "data": [
    {
      "order_no": "20180809111754HbtvYr7bD",
      "quote_name": "usdt",
      "quote_total": 0.5,
      "coin_rate": 0.001,
      "create_time": "2018-08-13 11:18:06",
      "coin_type": "1033",
      "quote_type": "1006",    
      "coin_rate_num": 0.001,      
      "coin_name": "ata",
      "quote_rate": 0.001,
      "quote_unit": 0.5,
      "quote_rate_num": 0.0005,      
      "coin_num": 1,    
      "order_id": 87760
    }
  ],
  "msg": "操作成功",
  "code": "0000",
  "err": ""
}
```

### GET  /vct-lh/api/coin/findSymbolInfo 获取交易对的信息

请求参数:

|参数名称    |是否必须 	|类型 	|描述 	   |默认值 	        |取值范围|
|:-:|:-:|:-:|:-:|:-:|:-:| 
|token |true 	|string |token| | |
|sign |true 	|string |签名| | | 

响应数据:

|参数名称|是否必须|数据类型|描述|取值范围|
|:-:   |:-:     |:-:   |:-: |:-:| 
|code  |true    |string|请求结果编码（0000为成功，其余均为失败）| 0000:成功;500:服务器异常;其他code异常信息参考返回信息err|
|data  |false   |string|请求结果（JSON格式字符串）| |
|msg   |false   |string|请求成功返回信息| |
|err   |false   |string|请求失败返回信息| |
|coin_name|false   |string |交易货币名称| soc、mgxt...|   
|coin_type |false   |string |交易（买入/卖出）币种编号 | |  
|quote_name|false   |string |报价货币名称| usdt、btc、eth、ht|  
|quote_type |false   |string |报价币种编号 | | 
|symbol |false   |string |交易对 | |
|num_decimals |false   |string |交易量需要保留的小数位数| |
|price_decimal |false   |string |交易价格需要保留的小数位数 | |

请求响应示例:
GET /vct-lh/api/coin/findSymbolInfo?token=XXXXXXXXX&sign=XXXXXXXX
```
{
  "data": [ 
    {
      "quote_name": "eth",
      "symbol": "bcxeth",
      "num_decimals": 4,
      "coin_name": "bcx",
      "price_decimal": 6,
      "coin_type": 1086,
      "quote_type": 1003
    },
    {
      "quote_name": "eth",
      "symbol": "bifieth",
      "num_decimals": 4,
      "coin_name": "bifi",
      "price_decimal": 6,
      "coin_type": 1087,
      "quote_type": 1003
    }
    ......
  ],
  "msg": "获取数据成功",
  "code": "0000",
  "err": ""
}
```







