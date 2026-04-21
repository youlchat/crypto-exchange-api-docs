[跳至主要内容](#)

本頁導覽

## IP限頻 ​

### HTTP IP限頻 ​

默認情況下, 每個IP允許在每5秒的時間窗口內發送最多600次請求。這個速率限制將統計所有打到 api.bybit.com , api.bybick.com , 以及本地站 api.bybit.kz 等域名的請求數量。
如果您遇到了 “403, access too frequent” 這樣的報錯, 它表示您的IP已經超過了限定的頻率, 這種情況下, 您應當斷開所有來自這個IP的活著的HTTP會話, 然後休息至少10分鐘。IP將會自動解除限制。

我們不建議您在這些限制的邊緣運行您的應用程序，以防異常的網絡活動導致意外違規。

### Websocket IP 限頻 ​

- 不要在5分鐘內構建超過500個連接, 這個限頻適用於所有發往 stream.bybit.com 以及本地站域名, 比如 stream.bybit.kz 的連接請求;
- 不要嘗試頻繁地構建連接與斷開連接;
- 訂閱行情數據時, 每個IP不要構建超過1,000個連接, 現貨、U本位期貨、幣本位期貨以及期權分開計算。

## 賬戶頻率限製 ​

警告

如果您收到這樣的響應 "retCode": 10006, "retMsg": "Too many visits!" , 則表示您觸發了帳戶頻率限制, 請等到頻率限制重置以後, 再繼續發送請求。

Bybit基於 每秒鍾 的滾動時間窗口來做頻率限製，並且是按 賬戶 （uid）來做劃分限製，每次請求API響應頭(response header)中都會包含如下字段：

- X-Bapi-Limit-Status - 該接口當前時間窗口剩余可用請求數
- X-Bapi-Limit - 該接口當前頻率限製上限
- X-Bapi-Limit-Reset-Timestamp - 如果您已超過該接口當前窗口頻率限製，該字段表示下個可用時間窗口的時間戳（毫秒），即什麽時候可以恢復訪問；如果您未超過該接口當前窗口頻率限製，該字段表示返回的是當前服務器時間（毫秒).

> Http 響應頭示例

```codeBlockLines_e6Vv
▶Response HeadersContent-Type: application/json; charset=utf-8Content-Length: 141X-Bapi-Limit: 10X-Bapi-Limit-Status: 9X-Bapi-Limit-Reset-Timestamp: 1672738134824
```

 

### 接口頻率限制表 ​

#### 交易 ​

請求方式 路徑 統一帳戶 是否可提頻 inverse linear option spot POST /v5/order/create 10/s 10/s 20/s Y /v5/order/amend 10/s 10/s 10/s Y /v5/order/cancel 10/s 10/s 20/s Y /v5/order/cancel-all 10/s 1/s 20/s Y /v5/order/create-batch 10/s 10/s 20/s Y /v5/order/amend-batch 10/s 10/s 20/s Y /v5/order/cancel-batch 10/s 10/s 20/s Y /v5/order/disconnected-cancel-all 5/s N GET /v5/order/realtime 50/s N /v5/order/history 50/s N /v5/execution/list 50/s N /v5/order/spot-borrow-check - 50/s N
#### 持倉 ​

請求方式 路徑 統一帳戶 是否可提頻 inverse linear option spot GET /v5/position/list 50/s - N /v5/position/closed-pnl 50/s - - N POST /v5/position/set-leverage 10/s 10/s - - N
#### 账户 ​

請求方式 路徑  頻率 是否可提頻 GET /v5/account/wallet-balance accountType=UNIFIED 50/s N /v5/account/withdrawal  50/s N /v5/account/borrow-history  50/s N /v5/account/borrow  1/s N /v5/account/repay  1/s N /v5/account/no-convert-repay  1/s N /v5/account/collateral-info  50/s N /v5/asset/coin-greeks  50/s N /v5/account/transaction-log accountType=UNIFIED 30/s N /v5/account/fee-rate category=linear 10/s N category=spot 5/s N category=option 5/s N category=inverse 10/s N
#### 資產 ​

請求方式 路徑 頻率 是否可提頻 GET /v5/asset/transfer/query-asset-info 60 req/min N /v5/asset/transfer/query-transfer-coin-list 60 req/min N /v5/asset/transfer/query-inter-transfer-list 60 req/min N /v5/asset/transfer/query-sub-member-list 60 req/min N /v5/asset/transfer/query-universal-transfer-list 5 req/s N /v5/asset/transfer/query-account-coins-balance 5 req/s N /v5/asset/deposit/query-record 100 req/min N /v5/asset/deposit/query-sub-member-record 300 req/min N /v5/asset/deposit/query-address 300 req/min N /v5/asset/deposit/query-sub-member-address 300 req/min N /v5/asset/withdraw/query-record 300 req/min N /v5/asset/coin/query-info 5 req/s N /v5/asset/exchange/order-record 600 req/min N POST /v5/asset/transfer/inter-transfer 60 req/min N /v5/asset/transfer/save-transfer-sub-member 20 req/s N /v5/asset/transfer/universal-transfer 5 req/s N /v5/asset/withdraw/create 5 req/s N /v5/asset/withdraw/cancel 60 req/min N
#### 用戶 ​

請求方式 路徑 頻率 是否可提頻 POST v5/user/create-sub-member 1 req/s N /v5/user/create-sub-api 1 req/s N /v5/user/frozen-sub-member 5 req/s N /v5/user/update-api 5 req/s N /v5/user/update-sub-api 5 req/s N /v5/user/delete-api 5 req/s N /v5/user/delete-sub-api 5 req/s N GET /v5/user/query-sub-members 10 req/s N /v5/user/query-api 10 req/s N /v5/user/aff-customer-info 10 req/s N
#### 全倉槓桿 ​

請求方式 路徑 頻率 是否可提頻 POST 全倉槓桿開關 5 req/s N POST 全倉槓桿設置 5 req/s N GET 查詢開關狀態和倍數 50 req/s N GET 查詢最大可藉數 50 req/s N GET 查詢幣種槓桿 50 req/s N GET 查詢負債幣種可還款金額 50 req/s N POST 設定現貨自動還款模式 5 req/s N GET 獲取現貨自動還款模式 50 req/s N GET 查詢固定利率借款掛單報價 5 req/s N POST 固定利率借款 1 req/s N POST 固定利率借款續借 1 req/s N GET 查詢固定利率借款訂單信息 5 req/s N GET 查詢固定利率借款合約信息 5 req/s N GET 查詢負債信息 5 req/s N
#### 價差交易 ​

請求方式 路徑 頻率 是否可提頻 POST 創建價差委托單 20 req/s N POST 修改價差委託單 20 req/s N POST 撤銷價差委託單 20 req/s N POST 價差-全部撤單 5 req/s N GET 查詢價差活動單 50 req/s N GET 查詢價差訂單歷史 50 req/s N GET 查詢價差成交歷史 50 req/s N
## 批量接口限頻說明 ​

提示

批次訂單接口（包括創建、修改和取消）的速率限制不會與單一的下改撤請求共享。 例如，單一下單接口頻率是100/秒, 批量下單接口是100/秒,，那麼當結合兩個接口一起下單時，
就擁有200單每秒的能力 。

#### 僅category=linear, inverse或spot時 ​

- 批量下單的接口，api rate limit：接口的頻次，還是統一沿用當前配置，但是計數消耗會根據實際的訂單數來消耗。（消耗數 = 請求數 * 請求中包含的訂單數），業務線配置相互獨立。
- 批量接口允許1-10orders/request，例如，批量下單請求一次，包含5個orders，則本次請求limit數量消耗5。
- 若1s內的最後一次請求的批量訂單，部分超限，則超過的部分會失敗（報錯超過上限），未超過的部分會成功。例如，這1s中，limit還剩5，但是此時下了一個包含8個orders的批量請求，
那麼前5個orders會下單成功，第6-8的orders，會報錯超過上限，下單失敗。

- IP限頻 HTTP IP限頻 Websocket IP 限頻
- 賬戶頻率限製 接口頻率限制表 交易 持倉 账户 資產 用戶 全倉槓桿 價差交易
- 批量接口限頻說明