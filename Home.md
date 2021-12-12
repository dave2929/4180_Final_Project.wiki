# Cat Drinking Water Fountain

Welcome to our ECE4180 Final Project wiki!

**Team Members: Yuxuan Yang, Kelin Yu, Yuqi He, Shiwei Yang**

**Georgia Institute of Technology**

# Table of Content
* [Project Idea](#project-idea)
* [Parts List](#parts-list)
* [Schematics](#schematics)
* [Source Code](#source-code)
* Future Improvement

# Project Idea
We all love cats and cats need to drink water. Drinking from a water plate is common and dull. Sometimes, we even forget to pour water into the plate.

Our project idea is to create a smart cat drinking water fountain. The water fountain consists of a pump to carry water from bottom to top, a water level sensor, a water quality sensor, a LED array to indicate current status, a UV light for sanitizing water, a Wi-Fi module, an external 5V power supply, and an MBed.

1. The water pump will pump water when there is enough water inside the water fountain and can be controlled by the website.<br />
1. The water level sensor measures the current water level and displays it on the LED array and the website.<br />
1. The water quality sensor measures the current water quality and displays it on the LED array and the website.<br />
1. The LED array consists of 4 RGB LEDs. The number of LEDs(1-4) turned on indicates current water level and the color of the LEDs(green or red) indicates current water quality.<br />
1. The UV light will sanitize water if the water quality is low and can be controlled by the website.<br />
1. The Wi-Fi module displays water level and water quality data and can control the water pump and the UV light.

# Parts List
![cat_drink_3d](https://github.com/dave2929/4180_Final_Project/blob/master/docs/cat_drink_3d.png)

# Schematics
![schematic](https://github.com/dave2929/4180_Final_Project/blob/master/docs/schematic.png)
Note: 5V external power supply is required. LED array consists of 4 RGB LEDs batched together.

# Source Code
Since the source code is 500 lines long, it is not shown on the wiki page. Source code (main.cpp) can be found in the repo. Please import the source code to MBed Cloud Compiler, compile, and upload to an MBed.
Note: Please configure the Wi-Fi Module(initialize, set mode, and connect to the internet) appropriately before running this program.
