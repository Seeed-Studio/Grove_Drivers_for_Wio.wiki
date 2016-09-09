Some Grove modules' hardware design is not natively compatible with Wio device, but can be remedied by workaround or hacking. In this guide, we will show you how to hack un-supported Grove to work with Wio.

## Grove - Encoder

_Fail on Wio Link, Wio Node_

To use `Grove - Encoder`, you need either using battery to power the board or some manual soldering workaround.
This is due to the RX pin of UART socket is pulled up to CP2102's TX pin and we put `Grove - Encoder` onto this UART socket. The pulling up may interact with the signal from encoder. We can fix this by shorting the resistor `R1` to enhance the pulling down of the encoder signal.

You can just solder off `R1` and then short the two pads of `R1` with a chunk of tin. Or, you can solder a jump wire onto the two pads of `R1`.

![encoderhack](https://cloud.githubusercontent.com/assets/5130185/18391116/7af6b522-76df-11e6-88f8-30ddb17531ca.jpg)

## Grove - LCD RGB Backlight

_Fail on Wio Link, Wio Node_

The `Grove - LCD RGB Backlight` works under 5V. But the communication signals can work with Wio Link's voltage 3.3V. So the thing we need to do is, power the `Grove - LCD RGB Backlight` with a 5V, e.g. We can grab 5V from USB.
