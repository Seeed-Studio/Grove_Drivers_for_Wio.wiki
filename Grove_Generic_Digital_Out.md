The Grove Generic Digital Out can output a digital signal to IO. It can control another device such as Arduino, Raspberry Pi and so on. It also can be read for digital IO state.

## API Description
### https://server_domain/v1/node/GenericDOutD0/onoff_status?access_token=your_token
Read back the status of this io

```
Request method: GET

Returns:

HTTP 200 { "onoff": [int value] }
onoff: int value, 1: on/high, 0: off/low
HTTP 400 {"error": "failure reason here"}
```

```
Curl example: 
curl -k https://server_domain/v1/node/GenericDOutD0/onoff_status?access_token=your_token

Response: 
{"onoff": 0}
```

### https://server_domain/v1/node/GenericDOutD0/onoff/[onoff]?access_token=your_token
Control a generic digital output by writing 1 to pull it high and 0 to pull it low.

```
Request method: POST

Arguments in URL:

[onoff]: int value, 1: on/pull high, 0: off/pull low
Returns:

HTTP 200 {"result": "OK"}
HTTP 400 {"error": "failure reason here"}
```

```
Curl example: 
curl -k -X POST https://server_domain/v1/node/GenericDOutD0/onoff/1?access_token=your_token

Response: 
{"result": "ok"}
```
