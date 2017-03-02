Some Grove modules' hardware design is not natively compatible with Wio device, but can be remedied by workaround or hacking. In this guide, we will show you how to hack un-supported Grove to work with Wio.

## Grove - Encoder

_Fail on Wio Link, Wio Node_

To use `Grove - Encoder`, you need either using battery to power the board or some manual soldering workaround.
This is due to the RX pin of UART socket is pulled up to CP2102's TX pin and we put `Grove - Encoder` onto this UART socket. The pulling up may interact with the signal from encoder. We can fix this by shorting the resistor `R1` to enhance the pulling down of the encoder signal.

You can just solder off `R1` and then short the two pads of `R1` with a chunk of tin. Or, you can solder a jump wire onto the two pads of `R1`.

![encoderhack](https://cloud.githubusercontent.com/assets/5130185/18391116/7af6b522-76df-11e6-88f8-30ddb17531ca.jpg)

## Grove - LCD RGB Backlight

_Fail on Wio Link, Wio Node_

The `Grove - LCD RGB Backlight` works under 5V. But the communication signals can be compatible with Wio Link/Node's 3.3V voltage. So the thing we need to do is, power the `Grove - LCD RGB Backlight` with a 5V, e.g. We can grab 5V from USB. Please pull out this Grove while OTA the Wio device.
 
Now found Wio Node I2C1 is not work, so use I2C0 port.

![](https://statics3.seeedstudio.com/images/104030001%201.jpg)

## Grove - Dust Sensor

_Fail on Wio Link, Wio Node_

Same as the `Grove - LCD RGB Backlight`, the `Grove - Dust Sensor` needs 5V power supply too. But the signal pin of `Grove - Dust Sensor` outputs 5V which will interfere in the GPIO of Wio Link/Node. The interaction may cause Wio Link/Node unable to OTA update its firmware. So we need inserting a 1K𝛀 resistor on the `SIG` line of `Grove - Dust Sensor`.

![dustsensor](https://cloud.githubusercontent.com/assets/5130185/18392169/5fa191c6-76e3-11e6-8041-4912d26126f7.jpg)

## Grove - SPDT Relay(30A)

_Fail on Wio Link, Wio Node_

The `Grove - SPDT Relay(30A)` works under 5V. But the communication signals can be compatible with Wio Link/Node's 3.3V voltage. We need to power the `Grove - SPDT Relay(30A)` with a 5V, e.g. We can grab 5V from USB. Please pull out this Grove while OTA the Wio device.

![spdtreplay](https://raw.githubusercontent.com/Seeed-Studio/Grove_Drivers_for_Wio/static/images/grove-spdt_relay_30a.jpg)


TBC📶🆖
