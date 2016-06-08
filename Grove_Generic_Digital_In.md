The Grove Generic Digital In check the digital input signal. It can connect to another device such as Arduino, Raspberry Pi and so on. It also push a Event when digital input change.

## API Description
### GET /v1/node/GenericDInD0/input
Read the input state of a generic digital input device

```
Request method: GET
Returns:
HTTP 200 { "input": [uint8_t value] }
input: uint8_t value, 1: on, 0: off
HTTP 400 {"error": "failure reason here"}
```
```
Curl example: 
curl -k https://iot.seeed.cc/v1/node/GenericDInD0/input

Response: 
{"input": 0}
```

### wss://iot.seeed.cc/v1/node/event
Push a Event when digital input change.

```
Request method: websocket

Events:

{"input_changed": [event data] }
int16_t value. Event data is the number of the PIN to which the grove is attached
Note:

When the websocket connection is opened, you need to send the access token of your node first. The token for this node is "your_token".

Example:

<script>
var ws = new WebSocket('wss://iot.seeed.cc/v1/node/event');
ws.onopen = function() {
    ws.send("your_token");
};
ws.onmessage = function (evt) {
    alert(evt.data);
};
</script>
```
```
Response: 
{"msg": {"input_changed": "14"}}
```
