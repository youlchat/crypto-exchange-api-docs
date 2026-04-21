[跳至主要内容](#)

## Get Kline ​

Get kline data

**Query Parameters**
- category string[] required Possible values: [ linear , inverse , spot ] Product type
- symbol string required Symbol name
- interval string[] required Possible values: [ 1 , 3 , 5 , 15 , 30 , 60 , 120 , 240 , 360 , 720 , D , M , W ] kline interval
- start integer start timestamp (ms). e.g., 1669852800000 (1 DEC 2022 UTC 0:00)
- end integer end timestamp (ms). e.g., 1671062400000 (15 DEC 2022 UTC 0:00)
- limit integer Default value: 200 Maximum 1000

**Responses**
- 200

---

successful operation

Loading...