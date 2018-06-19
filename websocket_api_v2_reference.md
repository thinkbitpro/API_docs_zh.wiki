# WebSocket API v2 参考

## WebSocket简介

关于WebSocket，摘录自[维基百科](https://zh.wikipedia.org/wiki/WebSocket)，如下：

> **WebSocket**是一种在单个TCP连接上进行全双工通讯的协议。WebSocket通信协议于2011年被IETF定为标准RFC 6455，并由RFC7936补充规范。WebSocket API也被W3C定为标准。<br/>
  WebSocket使得客户端和服务器之间的数据交换变得更加简单，允许服务端主动向客户端推送数据。在WebSocket API中，浏览器和服务器只需要完成一次握手，两者之间就直接可以创建持久性的连接，并进行双向数据传输。

## 连接频道

以**Beta**环境为例，使用WebSocket连接 **/v2/ticker/EOS_BTC** 频道，例如：

``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/ticker/EOS_BTC");
```

客户端请求为：

``` text
GET wss://ws.thinkbit-beta.com/v2/ticker/EOS_BTC HTTP/1.1
Host: ws.thinkbit-beta.com
Connection: Upgrade
Pragma: no-cache
Cache-Control: no-cache
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: zVu/qw6mod9ivrbSex2GBw==
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
```

服务端响应为：

``` text
HTTP/1.1 101 Switching Protocols
Date: Thu, 14 Jun 2018 11:49:21 GMT
Connection: upgrade
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Cache-Control: no-cache, no-store, must-revalidate
Upgrade: WebSocket
Sec-WebSocket-Accept: ip3WBDpEnyzPMRPngEgDZgM+6lU=
```

如果连接不存在的频道，服务器会响应HTTP 404状态码，例如：

``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/unknown");
```

客户端请求为：
``` text
GET wss://ws.thinkbit-beta.com/v2/unknown HTTP/1.1
Host: ws.thinkbit-beta.com
Connection: Upgrade
Pragma: no-cache
Cache-Control: no-cache
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: BP2dOFyaJFIIb2+E77/7fA==
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
```

服务器响应为：

``` text
HTTP/1.1 404 Not Found
Date: Thu, 14 Jun 2018 11:51:47 GMT
Content-Type: text/html
Transfer-Encoding: chunked
Connection: keep-alive
Server: nginx
Content-Encoding: gzip
```

如果连接的频道存在，但参数错误，例如交易对不存在，服务器响应后会主动断开连接，例如：
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/ticker/EOS");
```

客户端请求为：
``` text
GET wss://ws.thinkbit-beta.com/v2/ticker/EOS HTTP/1.1
Host: ws.thinkbit-beta.com
Connection: Upgrade
Pragma: no-cache
Cache-Control: no-cache
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: /ulaHe5O/DCNxbF30evMWQ==
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
```

服务端响应为：
``` text
HTTP/1.1 101 Switching Protocols
Date: Thu, 14 Jun 2018 11:54:49 GMT
Connection: upgrade
Expires: Thu, 01 Jan 1970 00:00:01 GMT
Cache-Control: no-cache, no-store, must-revalidate
Upgrade: WebSocket
Sec-WebSocket-Accept: 4RdyPxpw7+pNAG6bpU5l/gwSIEY=
```

## 推送格式
所有推送消息均为JSON，包含:
+ 预留状态码(**code**);
+ 数据(**data**)

示例如下：
``` javascript
{
    "code":0,   // 预留状态码，当前版本尚未使用
    "data":{
        ...     // 推送数据
    }
}
```


## 公共频道

### 大盘周期频道
URI：**/v2/market/history/{period}**  

| 参数名         | 类型        | 说明 | 是否必需 |
| ------------- |:------------- | :-----| :-----:|
| period | 字符串 | 行情周期 | 是 |

#### 周期参数(**period**)

|  参数  | 定义  |  参数  | 定义  |  参数  | 定义  |
| :---: | :---: | :---: | :---: | :---: | :---: |
|  1m   |  一分钟  |  1h   |  一小时  |  1d   |    日    |  
|  5m   |  五分钟  |  2h   |  两小时  |  1w   |    周    |
|  15m  | 十五分钟 |  4h   |  四小时  |  1M   |    月    |
|  30m  | 三十分钟 |  6h   |  六小时  |
|       |         |  12h  | 十二小时 |

连接示例：
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/market/history/1m");
```

推送示例：
``` javascript
{
    "code":0,
    "data":[
        {
            "time":1528986000000,   // 时间，单位毫秒  
            "values":[
                "0.00195183",       // 起始价
                "0.00195183",       // 结束价
                "0.00195183",       // 最低价
                "0.00195183",       // 最高价
                "0",                // 成交量
                "0",                // 成交额
                "0.00195183",       // 上一周期结束价
                "0",                // 成交笔数
                "8.33"              // 现量
            ],
            "pair":"EOS_BTC"        // 交易对名称
        },
        {
            "time":1528986000000,
            "values":[
                "0.08019",
                "0.08019",
                "0.08019",
                "0.08019",
                "0",
                "0",
                "0.08019",
                "0",
                "111.3"
            ],
            "pair":"TB_USDT"
        }
    ]
}
```

### 大盘报价频道
URI：**/v2/market/ticker**  

连接示例：
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/market/ticker");
```

推送示例：
``` javascript
{
    "code":0,
    "data":[
        {
            "time":1528986763185,           // 时间，单位毫秒
            "volume_current":"8.33",        // 现量
            "volume_24h":"0",               // 24小时成交量
            "increment_24h":"0",            // 24小时价格变化量
            "highest_24h":"0.00195183",     // 24小时最高价
            "lowest_24h":"0.00195183",      // 24小时最低价
            "lowest_ask":"0.00238328",      // 卖一价
            "lowest_ask_amount":"0.1",      // 卖一量
            "highest_bid":"0.00195608",     // 买一价
            "highest_bid_amount":"17.86",   // 买一量
            "current":"0.00195183",         // 现价
            "pair":"EOS_BTC"                // 交易对名称
        },
        {
            "time":1528986763995,
            "volume_current":"111.3",
            "volume_24h":"0",
            "increment_24h":"0",
            "highest_24h":"0.08019",
            "lowest_24h":"0.08019",
            "lowest_ask":"0",
            "lowest_ask_amount":"0",
            "highest_bid":"0",
            "highest_bid_amount":"0",
            "current":"0.08019",
            "pair":"TB_USDT"
        }
    ]
}
```

### 报价频道

URI：**/v2/ticker/{pair}**   
参数：

| 参数名 | 类型   | 说明       | 是否必需 |
| ------ | :----- | :--------- | :------: |
| pair   | 字符串 | 交易对名称 |    是    |

连接示例：
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/ticker/EOS_BTC");
```

推送示例：
``` javascript
{
    "code":0,
    "data":{
        "time":1528984385184,           // 时间，单位毫秒
        "volume_current":"8.33",        // 现量
        "volume_24h":"0",               // 24小时成交量
        "increment_24h":"0",            // 24小时价格变化量
        "highest_24h":"0.00195183",     // 24小时最高价
        "lowest_24h":"0.00195183",      // 24小时最低价
        "current":"0.00195183",         // 现价
        "highest_bid":"0.00195564",     // 买一价
        "highest_bid_amount":"12.39",   // 买一量
        "lowest_ask":"0.00238328",      // 卖一价
        "lowest_ask_amount":"0.1",      // 卖一量
        "pair":"EOS_BTC"                // 交易对名称
    }
}
```





### 周期行情频道

URI：**/v2/history/{pair}/{period}**  
参数：

| 参数名         | 类型        | 说明 | 是否必需 |
| ------------- |:------------- | :-----| :-----:|
| pair | 字符串 | 交易对名称 | 是 |
| period | 字符串 | 行情周期 | 是 |

#### 周期参数(**period**)

|  参数  | 定义  |  参数  | 定义  |  参数  | 定义  |
| :---: | :---: | :---: | :---: | :---: | :---: |
|  1m   |  一分钟  |  1h   |  一小时  |  1d   |    日    |  
|  5m   |  五分钟  |  2h   |  两小时  |  1w   |    周    |
|  15m  | 十五分钟 |  4h   |  四小时  |  1M   |    月    |
|  30m  | 三十分钟 |  6h   |  六小时  |
|       |         |  12h  | 十二小时 |

连接示例：
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/history/EOS_BTC/1m");
```

推送示例：  

``` javascript
{
    "code": 0,
    "data": [
        {
            "time":1528978140000,   // 时间，单位毫秒
            "values":[
                "0.00195183",       // 起始价
                "0.00195183",       // 结束价
                "0.00195183",       // 最低价
                "0.00195183",       // 最高价
                "0",                // 成交量
                "0",                // 成交额
                "0.00195183",       // 上一周期结束价
                "0",                // 成交笔数
                "8.33"              // 现量
            ],
            "pair":"EOS_BTC"         // 交易对名称
        }
    ]
}
```

### 成交频道

URI：**/v2/deal/{pair}**  
参数：

| 参数名         | 类型  | 说明          | 是否必需 |
| ------------- | :-----|:------------- | :-----:|
| pair | 字符串 | 交易对名称 | 是 |

连接示例：
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/deal/EOS_BTC");
```

推送示例：  

``` javascript
{
    "code": 0,
    "data": [        
        {
            "time":1528702831487,   // 时间，单位毫秒
            "values":[
                "0.00195183",       // 成交价
                "8.33"              // 成交量
            ],
            "side":"sell"           // 成交方向
        },
        {"time":1528696965362,"values":["0.00194654","2.41"],"side":"sell"}
    ]
}
```



### 订单频道

URI：**/v2/handicap/{pair}/{offset}/{accuracy}/{size}**  
参数：

| 参数名         | 类型        | 说明 | 是否必需 |
| ------------- |:------------- | :-----| :-----:|
| pair | 字符串 | 交易对名称 | 是 |
| size | 整型 | 档位数，可选：5、10、20 | 是 |
| offset | 整型 | 浮点位偏移量 | 是 |
| accuracy | 整型 | 统计精度 | 是 |

#### 统计精度(**accuracy**)
用于多空双方查询、订单推送接口，进位模式half_even

| 参数 |     定义      |
| :--: | :-----------: |
|  1   |  精度保留为1  |
|  2   | 精度保留为2.5 |
|  5   |  保留精度为5  |



#### 浮点位偏移量(**offset**)

用于涉及买卖双方的API，进位模式half_even，可选范围：**0～10**；
偏移量最大为10，当交易品种浮点位精度小于10时，最大偏移量为该交易品种浮点位精度

推送格式：

| 参数名         | 类型  | 说明          |
| :------------ | :-----|:------------- |
| asks | 数组 | 卖方订单档位集合 |
| bids | 数组 | 买方订单档位集合 |

连接示例
``` javascript
var socket = new WebSocket("wss://ws.thinkbit-beta.com/v2/handicap/EOS_BTC/0/1/5");
```

示例：
``` javascript
{
    "code":0,
    "data":{
        "asks":[
            {
                "values":[
                    "0.00241296",   // 卖价
                    "0.1"           // 卖量
                ]
            },
            {"values":["0.00241235","0.2"]},
            {"values":["0.00241082","0.1"]},
            {"values":["0.00241067","0.11"]},
            {"values":["0.00241052","0.1"]}
        ],
        "bids":[
            {
                "values":[
                    "0.00073762",   // 买价
                    "0.1"           // 买量
                ]
            },
            {"values":["0.00073767","0.1"]},
            {"values":["0.00073818","0.1"]},
            {"values":["0.00073889","0.1"]},
            {"values":["0.00073912","0.1"]}
        ]
    }
}
```
