# Cat Drinking Water Fountain

Welcome to our ECE4180 Final Project wiki!

**Team Members: Yuxuan Yang, Kelin Yu, Yuqi He, Shiwei Yang**

**Georgia Institute of Technology**

# Table of Content
* [Project Idea](#project-idea)
* [Parts List](#parts-list)
* [Schematics](#schematics)
* [Source Code](#source-code)
* [Future Improvement](#future-improvement)


# Project Idea
We all love cats and cats need to drink water. Drinking from a water plate is common and dull. Sometimes, we even forget to pour water into the plate.

Our project idea is to create a smart cat drinking water fountain that can help us take care of our animal friend. The water fountain consists of a pump to carry water from bottom to top, a water level sensor, a water quality sensor, a LED array to indicate current status, a UV light for sanitizing water, a Wi-Fi module, an external 5V power supply, and an MBed.

![block diagram](https://github.com/dave2929/4180_Final_Project/blob/master/docs/block_diagram.JPG)
1. The water pump will pump water when there is enough water inside the water fountain and can be controlled by the website.<br />
1. The water level sensor measures the current water level and displays it on the LED array and the website.<br />
1. The water quality sensor measures the current water quality and displays it on the LED array and the website.<br />
1. The LED array consists of 4 RGB LEDs. The number of LEDs(1-4) turned on indicates current water level and the color of the LEDs(green or red) indicates current water quality.<br />
1. The UV light will sanitize water if the water quality is low and can be controlled by the website.<br />
1. The Wi-Fi module displays water level and water quality data and can control the water pump and the UV light.


# Parts List
**3D model for the main fountain part:**

The 3D model file can be found in the repo.

![cat_drink_3d](https://github.com/dave2929/4180_Final_Project/blob/master/docs/cat_drink_3d.png)

**Water Level Sensor:**

A water level sensor is used to measure the depth of the water inside the sink by the analog signals it generates. If the analog output is high, the water level is high.

![water level](https://github.com/dave2929/4180_Final_Project/blob/master/docs/water_level.png)

Mbed | Water Level Sensor
--- | ---
3.3V | +
GND | -
P15 | S

**Water Turbidity Sensor (Water Quality Sensor):**

A water turbidity sensor is used to Measure the clearness of the water inside the sink. The analog output will be low if there are too many insoluble solids in the water. 

![water quality](https://github.com/dave2929/4180_Final_Project/blob/master/docs/water_quality.png)

Mbed | Water Turbidity Sensor
--- | ---
5V | +
GND | -
P16 | S

**UV light:**

The UV light we used in this project aims for the sterilization of the water. It has the same operating principle as LEDs.

![uv](https://github.com/dave2929/4180_Final_Project/blob/master/docs/uv.png)

Mbed | External Power | MOSFET | UV Light
--- | --- | --- | ---
P22 | | Control |	
&nbsp; | 5V | + of 3-pin side |	
&nbsp; | GND | - of 3-pin side |	
&nbsp; | | + of 2-pin side | +
&nbsp; | | - of 2-pin side | -

**RGB:**

For RGBs are used in this project. Only the green light and the red light are used. Green light means the water is clear; red light means the water is not so clear. Four RGBs are placed vertically in order to present the water level inside the sink. If the highest RGB is on, it means the water level is high.

![rgb](https://github.com/dave2929/4180_Final_Project/blob/master/docs/rgb.png)

Mbed | RGBs
--- | ---
P5, P7, P9, P11 | Red
P6, P8, P10, P12 | Green
NC | Blue
GND | GND

**DC-DC Step Up:**

The step-up booster is used to boost the voltage up so that the rated voltage of the water pump can be reached.

![dc-dc step up](https://github.com/dave2929/4180_Final_Project/blob/master/docs/dc-dc.png)

Mbed | External Power | Step Up | MOSFET | Motor of the Water Pumps
--- | --- | --- | --- | ---
P21 | | | Control |
&nbsp; | 5V | In+, Out+ | + of 3-pin side |
&nbsp; | GND | In-, Out- | - of 3-pin side |
&nbsp; | | | + of 2-pin side | +
&nbsp; | | | - of 2-pin side | -

**MOSFET:**

The MOSFET in this project is used to turn on the UV light and water pump.

![mosfet](https://github.com/dave2929/4180_Final_Project/blob/master/docs/mosfet.png)

Mbed	External Power	MOSFET	Motor of the Water Pumps	UV Light
P21, P22		Control		
	5V	+ of 3-pin side		
	GND	- of 3-pin side		
		+ of 2-pin side	+	+
		- of 2-pin side	-	-

**Wi-Fi Module:**

The Huzzah is used to generate the webpage that can control the pump and read the data from the water level sensor and water turbidity sensor.

![wifi](https://github.com/dave2929/4180_Final_Project/blob/master/docs/wifi.png)

Huzzah | Mbed | External Power
--- | --- | ---
GND | GND | GND
TX | P27 | 
RX | P28 | 
V+ | | 5V
RST | P26 | 

**WaterPump:**

The water pump used in this project aims to provide the effects of a small fountain. It draws water from the sink which then falls.

![pump](https://github.com/dave2929/4180_Final_Project/blob/master/docs/pump.png)

Mbed | External Power | Step Up | MOSFET | Motor of the Water Pumps
--- | --- | --- | --- | ---
P21 | | | Control | 	
&nbsp; | 5V | In+, Out+ | + of 3-pin side	
&nbsp; | GND | In-, Out- | - of 3-pin side	
&nbsp; | | | + of 2-pin side | +
&nbsp; | | | - of 2-pin side | -


# Schematics
![schematic](https://github.com/dave2929/4180_Final_Project/blob/master/docs/schematic.png)
Note: 5V external power supply is required. LED array consists of 4 RGB LEDs batched together.


# Source Code
Since the source code is 500 lines long, it is not shown on the wiki page. Source code (main.cpp) can be found in the repo. Please import the source code to MBed Cloud Compiler, compile, and upload to an MBed.

Note: Please configure the Wi-Fi Module(initialize, set mode, and connect to the internet) appropriately before running this program.


# Future Improvement
It seems cats don't really like RGBs. We could use a uLCD screen to display stats.

It seems cats also don't really like UV lights. We could add a cover.

A quieter pump can bring less noise but is more expensive.

Well designed mobile app looks better than a web page.