A client should be implemented to receive the data sent through the COM port like an arduino. Although I would like to use COBS, the arduino COBS library doesn't seem to work so instead it's limited to 0x01 to 0xFF...

It is intended to use one arduino to control both the left and right light spires. Because of the wattage you will need an external 5v power supply.

## byte structure 
| Header Byte | Type | Description |
| ----------- | ---- | ----------- |
| 0x01 | Modeset | 1 byte to switch the mode of the RGB LEDs from percentage (0x00) or travel (0x01). More modes could be implemented later, or serial data for other things such as a 16 segment display could be preceded by a header. |
| 0x02 | lights data | 6 byte sequence in the form of `PLAYER,HEADER,R,G,B,PERCENT` |

## Lights data

First byte is always 0x02.

Second byte is either 0x01 or 0x02 for player 1 or player 2.

R,G,B: Self explanatory. 0x01 to FF.

Percent: A byte from 0x01 to FF. In percent mode it's the percentage to fill, in travel mode it's how far along the LED has traveled.