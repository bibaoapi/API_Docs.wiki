# WebSocket API Reference 
## 订阅 KLine 数据 market.$symbol.kline.$period
成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：
 ``` 
{ 
  "sub": "market.$symbol.kline.$period", 
  "id": "自己定义,不做要求"                
}  
```
|参数名称| 是否必须 | 类型 |描述 |默认值  |取值范围 |
|:-:| :-:| :-:  | :-:|:-:|:-:|
|symbol   |　true   |string  |交易对  |	   |btcusdt,bchusdt,ltcusdt...... |
|period 　|  true   |string  |K线周期 |	   |1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1mon |

正确订阅的例子  

正确订阅
 ``` 
{
       "sub": "market.btcusdt.kline.1min",
       "id": "id1"
}
 ``` 
订阅成功返回数据的例子:
 ``` 
{
	"id": "123456",
	"subbed": "market.btcusdt.kline.1min",
	"status": "ok",
	"ts": 1527216735298
}
 ``` 
之后每当 KLine 有更新时，client 会收到数据，例子
 ``` 
{
	"ch": "market.btcusdt.kline.1min",
	"tick": {
		"high": 7777,
		"amount": 0.001,
		"vol": 7.777,
		"low": 7777,
		"count": 1,
		"id": 1527218220,
		"close": 7777,
		"open": 7777
	},
	"ts": 1527218227
} 
 ``` 
tick 说明
 ``` 
    "id": K线id,
    "amount": 成交量,
    "count": 成交笔数,
    "open": 开盘价,
    "close": 收盘价,当K线为最晚的一根时，是最新成交价
    "low": 最低价,
    "high": 最高价,
    "vol": 成交额, 即 sum(每一笔成交价 * 该笔的成交量) 
 ``` 
错误订阅的例子:
``` 
错误1: 
{
	"err-msg": "invalid symbol btcusdt",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215495328
}  
错误2: 
{
	"err-msg": "req with invalid topic1market.btcusdt.kline.1min",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215568729
}
 ``` 
## 请求 KLine 数据 market.$symbol.kline.$period
成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来请求数据：
 ``` 
{
       "req": "market.$symbol.kline.$period", 
       "id": "123456",
       "from":"以秒为单位的Long类型的时间撮[可选项]",
       "to":"以秒为单位的Long类型的时间撮[可选项]"
} 
或:
{
       "req": "market.$symbol.kline.$period", 
       "id": "123456" 
}
```
|参数名称 	|是否必须  |类型 |  描述     |默认值 |取值范围 |
| :-:     | :-:     | :-:  | :-:     |:-:    |:-:      |
|symbol  	|true 	  |string  |交易对  |	   |btcusdt,bchusdt,ltcusdt...... |
|period         |true     |string  |K线周期 |	   |1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1mon |
|from           |false    |long    |开始时间|       |例:1494478140 |
|to             |false    |long    |结束时间|       |例:1494478440 |

正确请求的例子
正确请求
```
{
       "sub": "market.btcusdt.kline.1min",
       "id": "id1"
}
```
请求成功返回数据的例子:
```
{       
        "id": "123456",
	"rep": "market.btcusdt.kline.1min",
	"status": "ok",
	"data": [{
		"high": 7660,
		"amount": 0,
		"vol": 0,
		"low": 7660,
		"count": 0,
		"id": 1527215940,
		"close": 7660,
		"open": 7660
	}, {
		"high": 7660,
		"amount": 0,
		"vol": 0,
		"low": 7660,
		"count": 0,
		"id": 1527216000,
		"close": 7660,
		"open": 7660
	}] 
}
```
错误请求的例子:
```
错误1:
{
	"err-msg": "invalid symbol btcusdt",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215495328
}
错误2:
{
	"err-msg": "req with invalid topic1market.btcusdt.kline.1min",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215568729
}
```
## 订阅 Market Depth 数据 market.$symbol.depth.$type
成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：
```
{
  "sub": "market.$symbol.depth.$type",
  "id":  "自己定义,不做要求"       
}
```
|参数名称|是否必须|类型 	|描述  |默认值 	 |取值范围 |
| :-:     | :-:     | :-:  | :-:     |:-:    |:-: |
|symbol |true 	 |string|交易对|	         |btcusdt,bchusdt,ltcusdt...... |
|type 	|true 	 |string|Depth 类型|     |step0, step1, step2, step3, step4, step5（合并深度0-5）；step0时，不合并深度 |
                                         
正确订阅的例子
正确订阅
```
{
       "sub": "market.btcusdt.kline.1min",
       "id": "id1"
} 
```
订阅成功返回数据的例子:
```
 {
	"id": "123456",
	"subbed": "market.btcusdt.depth.step0",
	"status": "ok",
	"ts": 1527217695964
}
```
之后每当 有更新时，client 会收到数据，例子:
```
 {
	"ch": "market.btcusdt.depth.step0",
	"tick": {
		"asks": [
			[7000, 0.001],
			[7636.04, 1]
		],
		"bids": [],
		"version": "7140053113",
		"ts": 1527217698009
	},
	"ts": 1527217698009
} 
```
 说明
```
  "asks": [
    [卖1价,卖1量]
    [卖2价,卖2量]
     "bids": [
    [买1价,买1量]
    [买2价,买2量]
```
错误订阅的例子:
错误1:
```
{
	"err-msg": "invalid symbol btcusdt",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215495328
}
错误2:
{
	"err-msg": "req with invalid topic1market.btcusdt.kline.1min",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215568729
}
```
## 请求 Market Depth 数据 market.$symbol.depth.$type
```
{
  "req": "market.$symbol.depth.$type",
  "id": "自己定义,不做要求"
}
```
|参数名称|是否必须|类型 	|描述  |默认值 	 |取值范围 |
| :-:     | :-:     | :-:  | :-:     |:-:    |:-: |
|symbol |true 	 |string|交易对|	         |btcusdt,bchusdt,ltcusdt...... |
|type 	|true 	 |string|Depth 类型|     |step0, step1, step2, step3, step4, step5（合并深度0-5）；step0时，不合并深度 |

请求成功返回数据的例子：
```
 {
	"data": {
		"asks": [
			[7000, 0.001],
			[7636.04, 1]
		],
		"bids": [
			[8000, 0.198]
		],
		"version": "7140053113",
		"ts": 1527217483332
	},
	"id": "123456",
	"rep": "market.btcusdt.depth.step0",
	"status": "ok",
	"ts": 1527217483332
} 
```
错误请求的例子:
```
错误1:
{
	"err-msg": "invalid symbol btcusdt",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215495328
}
错误2:
{
	"err-msg": "req with invalid topic1market.btcusdt.kline.1min",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215568729
}
```
## 订阅 Trade Detail 数据 market.$symbol.trade.detail
```
{
  "sub": "market.$symbol.trade.detail",
  "id": "自己定义,不做要求"
}
```
|参数名称|是否必须|类型 	|描述  |默认值 	 |取值范围 |
| :-:     | :-:     | :-:  | :-:     |:-:    |:-: |
|symbol |true 	 |string|交易对|	         |btcusdt,bchusdt,ltcusdt...... | 

订阅成功返回数据的例子： 
```
 {
	"id": "123456",
	"subbed": "market.btcusdt.trade.detail",
	"status": "ok",
	"ts": 1527218004620
}
```
之后每当 有更新时，client 会收到数据，例子:
```
 {
	"ch": "market.btcusdt.trade.detail",
	"tick": {
		"data": [{
			"amount": 0.001,
			"price": 7777,
			"id": 1461,
			"direction": "sell",
			"ts": 1527218150000
		}],
		"ts": 1527218151020
	},
	"ts": 1527218151020
}
```
错误订阅的例子:
```
错误1:
{
	"err-msg": "invalid symbol btcusdt",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215495328
}
错误2:
{
	"err-msg": "req with invalid topic1market.btcusdt.kline.1min",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215568729
}
```
## 请求 Trade Detail 数据 market.$symbol.trade.detail
```
{
  "req": "market.$symbol.trade.detail",
  "id": "自己定义,不做要求"
}
```
|参数名称|是否必须|类型 	|描述  |默认值 	 |取值范围 |
| :-:     | :-:     | :-:  | :-:     |:-:    |:-: |
|symbol |true 	 |string|交易对|	         |btcusdt,bchusdt,ltcusdt...... | 

请求成功返回数据的例子： 
```
{
	"data": [{
		"amount": 0.001,
		"price": 7777,
		"id": 1461,
		"direction": "sell",
		"ts": 1526972816000
	}, {
		"amount": 0.001,
		"price": 7770,
		"id": 1462,
		"direction": "sell",
		"ts": 1526973162000
	}, {
		"amount": 0.001,
		"price": 7666,
		"id": 1463,
		"direction": "sell",
		"ts": 1526973223000
	}, {
		"amount": 0.001,
		"price": 8880,
		"id": 1464,
		"direction": "sell",
		"ts": 1526973223000
	}, {
		"amount": 0.001,
		"price": 7660,
		"id": 1465,
		"direction": "sell",
		"ts": 1526973238000
	}],
	"id": "123456",
	"rep": "market.btcusdt.trade.detail",
	"status": "ok"
}
```
 说明
```
      "price":     成交价, 
      "amount":    成交量,
      "direction": 成交方向,
      "tradeId":   成交ID,
      "ts":        时间戳 
```
错误请求的例子:
```
错误1:
{
	"err-msg": "invalid symbol btcusdt",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215495328
}
错误2:
{
	"err-msg": "req with invalid topic1market.btcusdt.kline.1min",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215568729
}
```






## 请求 Market Detail 数据 market.$symbol.detail
```
{
  "req": "market.$symbol.detail",
  "id": "自己定义,不做要求"
}
```
|参数名称|是否必须|类型 	|描述  |默认值 	 |取值范围 |
| :-:     | :-:     | :-:  | :-:     |:-:    |:-: |
|symbol |true 	 |string|交易对|	         |btcusdt,bchusdt,ltcusdt...... | 

请求成功返回数据的例子：
```
 {
    "data": {
        "high": "0.02500000000000000000",
        "amount": "2998.00000000",
        "vol": "58.6868200000000000000000000000",
        "low": "0.01914200000000000000",
        "count": "10",
        "id": 17917347863,
        "version": 17917347863,
        "close": "0.02500000000000000000",
        "open": "0.01914200000000000000"
    },
    "id": "1534128943",
    "rep": "market.mgxtusdt.detail",
    "status": "ok"
}
```
错误请求的例子:
```
错误1:
{
	"err-msg": "invalid symbol btcusdt",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215495328
}
错误2:
{
	"err-msg": "req with invalid topic1market.btcusdt.kline.1min",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215568729
}
```
## 订阅  Market Detail 数据 market.$symbol.detail
```
{
  "sub": "market.$symbol.detail",
  "id": "自己定义,不做要求"
}
```
|参数名称|是否必须|类型 	|描述  |默认值 	 |取值范围 |
| :-:     | :-:     | :-:  | :-:     |:-:    |:-: |
|symbol |true 	 |string|交易对|	         |btcusdt,bchusdt,ltcusdt...... | 

订阅成功返回数据的例子： 
```
{
    "id": "1534129361",
    "subbed": "market.mgxtusdt.detail",
    "status": "ok",
    "ts": 1534129561488
}
```
之后每当 有更新时，client 会收到数据，例子:
``` 
{
    "ch": "market.atausdt.detail",
    "tick": {
        "high": 0.5583,
        "amount": 0,
        "vol": 0,
        "low": 0.5583,
        "count": 0,
        "id": 15112885229,
        "version": 15112885229,
        "close": 0.5583,
        "open": 0.5583
    },
    "ts": 1534130287
}
```
错误订阅的例子:
```
错误1:
{
	"err-msg": "invalid symbol btcusdt",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215495328
}
错误2:
{
	"err-msg": "req with invalid topic1market.btcusdt.kline.1min",
	"err-code": "bad-request",
	"id": "123456",
	"status": "error",
	"ts": 1527215568729
}
```




















