[跳到主要内容](#__docusaurus_skipToContent_fallback)

本页总览

# Open Interest

## Stream Description ​

Option open interest for specific underlying asset on specific expiration date. E.g. ethusdt@openInterest@221125

## URL PATH ​

/market

## Stream Name ​

underlying@optionOpenInterest@<expirationDate>

## Update Speed ​

60s

## Response Example ​

```codeBlockLines_aHhF
[    {      "e":"openInterest",         // Event type      "E":1668759300045,          // Event time      "s":"ETH-221125-2700-C",    // option symbol      "o":"1580.87",              // Open interest in contracts      "h":"1912992.178168204"     // Open interest in USDT    }]
```

 

- Stream Description
- URL PATH
- Stream Name
- Update Speed
- Response Example