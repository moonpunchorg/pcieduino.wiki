# Welcome to the PCIeDuino wiki!

PCIeDuino is an Android clone with a full-sized mini-PCIe card form factor. It is based on [SparkFun Pro Micro 3.3V/8MHz board](https://www.sparkfun.com/products/12587).

## Functional diagram

![PCIeDuino functional diagram](http://i.imgur.com/At7pJQa.png)

## Bill of Materials

The [bill of materials (BOM) spreadsheet](https://docs.google.com/spreadsheets/d/17eRGNy3vjz6s4wwoQUaSBtP6ZTE8dz40o140uzwum68/edit?usp=sharing) is on Google Drive (no login required).

## Software

Currently need manual flashing with `avrdude`, as the Arduino IDE on ARM platforms don't seem to work too well. Need to press the reset button x2 (to go into bootloader mode) to flash.

Bootloader can be flashed only with external connector (through the ISP header), as the USB line seem to cut connection at around 80% during the firmware upload, leaving the board in an unusable state!

(Details will follow)

## Where to buy?

* It's available [on Tindie](https://www.tindie.com/products/imrehg/pcieduino/).

## License

The hardware design and wiki content is released under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)

![CC BY-SA 3.0](https://licensebuttons.net/l/by-sa/3.0/88x31.png)