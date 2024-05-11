# SMS outbound sending_V2
Downstream SMS interface

- URL: `https://api2.nxcloud.com/api/sms/mtsend_v2`
- Method: `POST`
- Content-Type: `application/json`
- Requires authentication: Yes

## Authentication Mechanism

Please refer to the following link for authentication rules: [API Protocol](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## Request Parameters

### Header Parameters:

| Parameter Name | Type   | Required | Example  | Description                                                 |
| -------------- | ------ | -------- | -------- | ----------------------------------------------------------- |
| accessKey      | String | Yes      | fme2na3kdi3ki | User identity identifier                                    |
| ts             | String | Yes      | 1655710885431 | Current timestamp of the request (in milliseconds). The maximum allowed time difference is 60 seconds on the server side. |
| bizType        | String | Yes      | 2        | WhatsApp business type, fixed value "2"                      |
| action         | String | Yes      | login    | WhatsApp business operation, fixed value "login"             |
| sign           | String | Yes      | 6e9506557d1f289501d333ee2c365826 | API input parameter signature, [signature algorithm](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A) |

### Body Parameters: None

## Response Parameters

| Parameter Name | Type       | Description   |
| -------------- | ---------- | ------------- |
| code           | String     | Result code   |
| messageid      | String     | The SMS ID returned by the system. |
| result         | String     | Request result description |

## Response Example

### Successful Example
```json
{"result":"Request Successfully","code":"0","messageid":"333444555666"}
```

### Failed Example
```json
{"result":"Application isn't available or key is wrong","code":"1","messageid":""}
```

## Response Code Explanation

|code|说明|
|----- |-----|
|0 |The request is successful.  |
|1000~10XX |For more information,[Common API authentication error codes](https://github.com/nxtele/http-api-document/wiki/API接口调用约定#cjcwm) |
|1 |The application is unavailable or the key is incorrect.   |
|2 |The parameter is incorrect or empty.  |
|3 |The balance isn't enough   |
|4 |The content is empty or contains invalid keywords.   |
|5 |The content is too long.   |
|6 |Wrong Number   |
|8 |sourceaddress/sender must be 1-20 digits or English letters.   |
|9|Invalid IP address   |
|27|The frequency limit is enabled and the maximum number allowed to be sent within one hour (5 messages per hour) for the same number has been reached.|
|28|TPS throttling is enabled, and the current traffic has reached the configured TPS flow rate limit.   |
|88 |Request failed  |
|99 |System error  |
|102|The current account or the agent account has been disabled. |
|104|The application of the verification code channel cannot submit more than 5 numbers at a time.  |
