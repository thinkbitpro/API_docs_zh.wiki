# 交易 API
+ [协议及请求](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/trade_api_reference#1-协议及请求)
+ [请求时间校验（重要，请仔细阅读）](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/trade_api_reference#2-请求时间校验)
+ [请求频率限制（重要，请仔细阅读）](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/trade_api_reference#3-请求频率限制)
+ [请求签名校验（重要，请仔细阅读）](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/trade_api_reference#4-请求签名校验)
+ [错误通知](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/trade_api_reference#4-错误通知)
+ [账户API](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/trade_api_reference#账户服务)
+ [订单API](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/trade_api_reference#订单服务)

# 行情 API v2
## REST 行情 API
+ [REST简介](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v2_reference#REST简介)
+ [响应格式](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v2_reference#响应格式)
+ [端点](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v2_reference#路径)
    + [大盘周期数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v2_reference#大盘周期数据)
    + [大盘报价数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v2_reference#大盘报价数据)
    + [报价数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v2_reference#报价数据)
    + [周期行情数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v2_reference#周期行情数据)
    + [成交数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v2_reference#成交数据)
    + [订单数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v2_reference#订单数据)

## WebSocket API
+ [WebSocket简介](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#WebSocket简介)
+ [连接频道](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#连接频道)
+ [推送格式](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#推送格式)
+ [公共频道](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#公共频道)
    + [大盘周期频道](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#大盘周期频道)
    + [大盘报价频道](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#大盘报价频道)
    + [报价频道](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#报价频道)
    + [周期行情频道](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#周期行情频道)
    + [成交频道](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#成交频道)
    + [订单频道](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v2_reference#订单频道)

# ~~行情 API v1~~

## REST 行情 API
+ [REST简介](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v1_reference#REST简介)
+ [报价数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v1_reference#报价数据)
+ [大盘数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v1_reference#大盘数据)
+ [历史行情数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v1_reference#单个交易交易对历史行情数据)
+ [历史时期行情数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v1_reference#单个交易对某历史时期行情数据)
+ [逐笔成交数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v1_reference#逐笔成交数据)
+ [买卖双方数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v1_reference#单个品种买卖双方数据)
+ [获取服务器时间](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/rest_api_v1_reference#获取服务器时间)

## WebSocket 行情 API
+ [WebSocket简介](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v1_reference#WebSocket简介)
+ [订阅与退订](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v1_reference#topic)
+ [报价数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v1_reference#报价数据)
+ [大盘数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v1_reference#大盘数据)
+ [行情数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v1_reference#单个交易对行情数据)
+ [逐笔成交数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v1_reference#逐笔成交数据)
+ [买卖双方数据](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/websocket_api_v1_reference#单个交易对买卖双方数据)

## 行情数据格式
+ [JSON简介](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/dataformat_reference#JSON简介)
+ [状态码](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/dataformat_reference#状态码)
+ [关键字](https://github.com/thinkbitpro/API_docs_zh-CN/wiki/dataformat_reference#关键字)
