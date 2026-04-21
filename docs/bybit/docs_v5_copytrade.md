[Skip to main content](#)

On this page

## Become A Master Trader ​

Please go here to apply to become a Master Trader

## Create The API KEY ​

"Contract - Orders & Positions" are mandatory permissions for Copy Trading orders

## Understand The Scope ​

From time being copy trading accounts can only trade USDT Perpetual symbols. Please
check the field copyTrading from Get Instruments Info

## Place The Copy Trading Order ​

Use V5 Place Order endpoint to place a Copy Trading order

```codeBlockLines_e6Vv
POST /v5/order/create HTTP/1.1Host: api-testnet.bybit.comX-BAPI-SIGN: XXXXXXX-BAPI-API-KEY: xxxxxxxxxxxxxxxxxxX-BAPI-TIMESTAMP: 1698376189371X-BAPI-RECV-WINDOW: 5000Content-Type: application/jsonContent-Length: 207{    "symbol": "BTCUSDT",    "side": "Buy",    "orderType": "Limit",    "category": "linear",    "qty": "0.1",    "price": "29000",    "timeInForce": "GTC",    "positionIdx": 1}
```

 

- Become A Master Trader
- Create The API KEY
- Understand The Scope
- Place The Copy Trading Order