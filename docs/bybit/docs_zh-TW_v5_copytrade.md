[跳至主要内容](#)

本頁導覽

## 成為交易達人 ​

請前往 這裡 申請成為交易達人

## 創建API KEY ​

"合約 - 訂單 持倉"是跟單交易的必選權限項

## 支持範圍 ​

目前, 統一帳戶支持跟單交易, 但是只能交易部分USDT永續合約對. 請通過該 查詢可交易產品的規格信息 接口, 檢查其中的 copyTrading 字段, 來了解
支持的具體交易對

## 下單示例 ​

使用V5 創建訂單 接口來創建一個帶單

```codeBlockLines_e6Vv
POST /v5/order/create HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1698376189371X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 207{    "symbol": "BTCUSDT",    "side": "Buy",    "orderType": "Limit",    "category": "linear",    "qty": "0.1",    "price": "29000",    "timeInForce": "GTC",    "positionIdx": 1}
```

 

- 成為交易達人
- 創建API KEY
- 支持範圍
- 下單示例