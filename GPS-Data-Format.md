# GPS Data Format

## Decimal Degrees Format
This project uses **Decimal Degrees** for its GPS data. This geographic coordinate format is used rather than other popular formats because these values can be easily stored as floating point values.

Decimal Degrees have the following format: << latitude >> << N or S >> << longitude >> << E or W >>
* Example: 40.446° N 79.982° W
* Floating point variables, `latitude` and `longitude`, can be created by multiplying their corresponding degree values by +1 or -1 according to their cardinal direction (+1 for N or E) (-1 for S or W)
* Example: `latitude = 40.446 * 1` and `longitude = 79.982 * -1`

## Calculating Decimal Degrees Format from GPS Hat
Please refer to this page for conversions between [geographic coordinate formats](https://en.wikipedia.org/wiki/Geographic_coordinate_conversion)