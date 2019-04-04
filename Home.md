# Pink flamingo's automated plant health system

## Introduction

This school project is a projcet to monitor the health of a plant.
The plant will check the humidity of the soil, the amount of light, the humidity of the air and the temperature. There is also a motion sensor. This can be used when someone tries to steal your plant.
We have a solanoid valve that can water your plant automatically.

### parts in this wiki

* Requirements
* [Programming the ESP module](https://github.com/Kwinnieprince/pink_flamingo/wiki/Programming-the-ESP-module)
* [Starting with the IBM cloud](https://github.com/Kwinnieprince/pink_flamingo/wiki/Starting-with-the-IBM-cloud)
* [Using NodeRed](https://github.com/Kwinnieprince/pink_flamingo/wiki/Starting-with-the-IBM-cloud)

### Requirements

* 1 [ESP-8266](https://www.aliexpress.com/item/V3-Wireless-module-NodeMcu-4M-bytes-Lua-WIFI-Internet-of-Things-development-board-based-ESP8266-esp/32695765142.html?spm=2114.search0604.3.45.ce6c3b6bwHPccp&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=79c74ca9-cd5a-4f40-af20-ae2b6dd830a4-9&algo_pvid=79c74ca9-cd5a-4f40-af20-ae2b6dd830a4) (NodeMcu)
* 1 DHT11 or a DHT22 if you want to have more accurate results
* A PID sensor (Motion sensor)
* Soil moisture sensor (Flying fish)
* Light sensor (Flying fish)
* Electric solenoid valve 12V DC Normally closed
* Songle SRD-05VDC-SL-C (Relay)
* Some breadboards (we used 3)
* Tubing for watering the plant (In case you have the solenoid valve, you need to use threaded 1/4inch tubing)
* An LED
* Jumper wires (Male-Male (Homosexual) & Male-Female (Heterosexual) & Female-Female (Lesbian))
* Micro-USB cable
* 12V DC power outlet

### First steps

1. set the ESP module on a breadboard

    <img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/IMG_7188.jpg" alt="esp module" width="300">

2. Setup the sensors on the breadboard and set the voltage pins correctly

3. Connect the sensors to the ESP module

    <img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/earthSensor.png" alt="earth sensor" width="300">
    <img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/airSensor.png" alt="earth sensor" width="300">
    <img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/Led.png" alt="earth sensor" width="300">
    <img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/lightSenor.png" alt="earth sensor" width="300">
    <img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/relay.png" alt="earth sensor" width="300">

4. Now we can start programming the ESP module and use the IBM cloud