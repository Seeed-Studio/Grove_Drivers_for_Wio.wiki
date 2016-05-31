The Grove Generic Analog In can read external analog value, range on 0~1023. 

## API Description
### https://server_domain/v1/node/GenericAInA0/analog?access_token=your_token
Read the ADC measurement of a generic analog device. The full range is 0~1023.

```
Request method: GET

Returns:

HTTP 200 { "analog": [int value] }
analog: int value, The measurement of ADC, 0~1023
HTTP 400 {"error": "failure reason here"}
```
```
Curl example: 
curl -k https://server_domain/v1/node/GenericAInA0/analog?access_token=your_token

Response: 
{"analog": 2}
```
