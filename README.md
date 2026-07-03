# Anemosens-XYBoard

An analog Hall sensor PCB for adapting the [nerdiy.de Anemosens V1.1 DIY wind sensor](https://nerdiy.de/de_de/produkt/anemosens-v1-1-teile-fuer-3d-druckbares-anemometer-3d-druckbar-stl-dateien/) for use with analog weather-station electronics.

The board uses three Hall sensors:

- one sensor for wind-speed pulse detection
- two sensors for analog X/Y wind-direction sensing

The aim is to provide simple, low-level analog outputs that can be used by downstream analog processing circuitry.

## Project status

Rev A is designed around the Anemosens V1.1 3D-printable mechanical design. The PCB, magnet placement, Hall sensor orientation, and downstream calibration should all be checked as the dimensions will vary slightly depending on printing method.

## Outputs

The board provides:

- `5V`
- `GND`
- wind-speed pulse output
- wind-direction X output
- wind-direction Y output

The X/Y outputs are intended to be centred around the Hall sensor quiescent voltage, with positive and negative movement as the wind vane magnet rotates.

## Assembly

For Rev A, the board uses the following parts. Check the KiCad schematic and exported BOM for the latest version before ordering.

| Qty | Part |
| ---: | --- |
| 3 | 100 nF 0603 capacitors |
| 3 | 4.7 nF 0603 capacitors |
| 1 | 10 µF 0603 capacitor |
| 1 | JST-SH 5-pin board connector |
| 2 | 3-pin 1.27 mm headers |
| 3 | 470 Ω 0603 resistors |
| 1 | 10 Ω 0603 resistor |
| 2 | DRV5055 TO-92 flat Hall sensors, A3 or A4 sensitivity |
| 1 | DRV5055 SOT-23-3 Hall sensor, matching A3 or A4 as required |
| 1 | SRV05-4 SOT-23-6 ESD / transient protection array |

Suggested DigiKey parts are listed here:

https://gist.github.com/rickboyce/4b34b165e9dc9aa51e8f8bb870ae2cce

The gist includes specific DigiKey links and notes on choosing the DRV5055 A3 or A4 Hall sensor sensitivity.

## Hall sensor options

The DRV5055 is available in several sensitivity ranges. For this board, the intended test options are:

- **A3** — higher sensitivity, useful if the magnet field at the sensor is relatively weak
- **A4** — lower sensitivity, useful if the magnet is close to the sensor or the signal would otherwise saturate

For best results, use matching sensitivity variants for the two X/Y direction sensors. The wind-speed sensor can be selected separately if required.

## Connector notes

Rev A uses a 5-pin JST-SH style connector for the main board connection.

## Mechanical notes

This PCB is intended to fit into or alongside the nerdiy.de Anemosens V1.1 3d printed sensor. You will need to buy the Anemosens V1.1 STLs separately from nerdiy.de.

## Licence and attribution

This PCB is an independent adapter board intended for use with the Anemosens V1.1 mechanical design by nerdiy.de.

The Anemosens V1.1 mechanical design and STL files are available separately from nerdiy.de:

https://nerdiy.de/de_de/produkt/anemosens-v1-1-teile-fuer-3d-druckbares-anemometer-3d-druckbar-stl-dateien/