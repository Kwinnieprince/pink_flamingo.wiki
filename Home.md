# Pink flamingo's automated plant health system

## Image of the project

<img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/IMG_8583.jpg" alt="earth sensor" width="600">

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
* 1 [DHT11 or a DHT22](https://www.aliexpress.com/item/Digital-Temperature-and-Humidity-Sensor-DHT11-DHT22-AM2302B-AM2301-AM2320-Temperature-and-Humidity-Sensor-For-Arduino/32901733917.html?spm=2114.search0604.3.6.13853488BSz0uk&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=f50bfcb2-1ee7-4813-902f-cc65afd89936-3&algo_pvid=f50bfcb2-1ee7-4813-902f-cc65afd89936) if you want to have more accurate results
* A [PIR sensor](https://www.aliexpress.com/item/MOOL-5PCS-HC-SR501-Adjust-Ir-Pyroelectric-Infrared-PIR-Humen-Motion-Sensor-Detector-Modules-for-Arduino/32910515967.html?spm=2114.search0604.3.184.718e35d9tWzF3P&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=249acef7-722f-4157-8ad9-ac5eeb41c66d-27&algo_pvid=249acef7-722f-4157-8ad9-ac5eeb41c66d) (Motion sensor)
* [Soil moisture sensor](https://www.aliexpress.com/item/5pcs-Soil-Hygrometer-Humidity-Detection-Module-Moisture-Water-Sensor-Soil-moisture-for-telediphone/32845500262.html?spm=2114.search0604.3.9.47666ccbfk5S6p&s=p&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=9fcabb44-8ce1-47ec-a077-3613dc902539-1&algo_pvid=9fcabb44-8ce1-47ec-a077-3613dc902539) (Flying fish)
* [Light sensor](https://www.aliexpress.com/item/1PCS-Optical-Sensitive-Resistance-Light-Detection-Photosensitive-Sensor-Module-for-arduino-4pin-DIY-Kit/32925178133.html?spm=2114.search0604.3.41.445a1097OC3Nd6&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=56e6ddcf-c139-41e4-a237-7a5d335f7751-8&algo_pvid=56e6ddcf-c139-41e4-a237-7a5d335f7751) (Flying fish)
* [Electric solenoid valve](https://ussolid.com/1-4-brass-electric-solenoid-valve-12v-dc-normally-closed-viton.html) 12V DC Normally closed
* [Songle SRD-05VDC-SL-C](https://www.tinytronics.nl/shop/nl/diversen/relais/relais-5v-250vac-10a) (Relay)
* Some [breadboards](https://www.aliexpress.com/item/Breadboard-830-Point-Solderless-PCB-Bread-Board-MB-102-MB102-Test-Develop-DIY/32701019904.html?spm=2114.search0604.3.49.38d63e44Lp3zzi&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=26066c22-6082-431d-827c-19be81cc207f-9&algo_pvid=26066c22-6082-431d-827c-19be81cc207f) (we used 3)
* Tubing for watering the plant (In case you have the solenoid valve, you need to use threaded 1/4inch tubing)
* An [LED](https://www.aliexpress.com/item/50Pcs-lot-5mm-Light-Diode-DIY-Kit-White-Yellow-Red-Blue-Green-Round-Water-Clear-Top/32824142089.html?spm=2114.search0604.3.40.3a306341yj1KLp&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=a638c122-a5c5-4af2-b0e3-c7b847f59238-8&algo_pvid=a638c122-a5c5-4af2-b0e3-c7b847f59238)
* [Jumper wires](https://www.aliexpress.com/item/Free-shipping-Dupont-line-40pcs-10cm-male-to-male-jumper-wire-Dupont-cable-breadboard-cable-jump/32700513558.html?spm=2114.search0604.3.57.2e3d7fdafTBTRM&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=5b9844b0-6ce7-4490-a1ba-98f891c0bb34-8&algo_pvid=5b9844b0-6ce7-4490-a1ba-98f891c0bb34) (Male-Male (Homosexual) & Male-Female (Heterosexual) & Female-Female (Lesbian))
* [Micro-USB cable](https://www.aliexpress.com/item/ZNP-Micro-USB-Cable-3A-Fast-Charging-Microusb-Charger-Cord-For-Samsung-Xiaomi-Redmi-Note-5/32982203310.html?spm=2114.search0604.3.49.5b44197apfoBUv&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=19cb5e70-afe3-4c7a-ab73-37f8335b1e48-8&algo_pvid=19cb5e70-afe3-4c7a-ab73-37f8335b1e48)
* [12V DC power supply](https://www.aliexpress.com/item/12V-LED-Adapter-AC-220V-to-DC-12V-Power-Supply-1A-2A-3A-5A-6A-8A/32798856583.html?spm=2114.search0604.3.88.66f0770f0kfBgr&ws_ab_test=searchweb0_0,searchweb201602_9_10065_10068_319_317_10696_10084_453_10083_454_10618_10304_10307_10820_10821_537_10302_536_10843_10059_10884_10887_321_322_10103,searchweb201603_61,ppcSwitch_0&algo_expid=0caffd09-825b-44a6-8bcb-1beea06fb64b-15&algo_pvid=0caffd09-825b-44a6-8bcb-1beea06fb64b)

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

4. Now we can [start programming](https://github.com/Kwinnieprince/pink_flamingo/wiki/Programming-the-ESP-module) the ESP module and [use the IBM cloud](https://github.com/Kwinnieprince/pink_flamingo/wiki/Starting-with-the-IBM-cloud)