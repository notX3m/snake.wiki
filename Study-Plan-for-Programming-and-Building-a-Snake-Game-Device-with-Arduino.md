# Study Plan for Programming and Building a Snake Game Device with Arduino

### Tip: if you have trouble with something, simply ask Chatgpt about it

## Materials

- [One 16 by 16 RGB LED matrix](https://www.amazon.com/WESIRI-WS2812B-Flexible-Individually-Addressable/dp/B07PB2P81N/ref=sr_1_1?crid=F9LY0ZFMM46T&dib=eyJ2IjoiMSJ9.yOtHQPal4rlirjLJAi-dInEC6a0r1q0um9ZcuVkHwbSHe9-pyi9TX1WX1aTNNyRW6yGlfHkXjBBgOALkintkFuN1qWKw3dOnWWpnAeV_9_-gKy2LpFOgo0xEtwXhnObT.IOdZXZDn5rBeYYctu4SCB8EL2UPQj59RuJZLqWgHcXE&dib_tag=se&keywords=16%2Bby%2B16led%2Bmatrix&qid=1729199210&sprefix=16%2Bby%2B16led%2Bmatri%2Caps%2C144&sr=8-1&th=1)
- [ELEGOO UNO Project Super Starter Kit (Not everything in the kit will be used. I just recommend buying this so after watching my tutorial you will have the experience to make something on your own, also most of the things you will need are in here)](https://www.amazon.com/ELEGOO-Project-Tutorial-Controller-Projects/dp/B01D8KOZF4/ref=sr_1_3?sr=8-3)

### Materials Optional to Make the Snake Game Portable

- [One Arduino Nano V3.0.](https://amazon.com/dp/B0DFGR288F/ref=twister_B0DHPDSK5L?_encoding=UTF8&th=1)
- [One of any type of soldering iron kit as long as it has soldering wire and paste.](https://www.amazon.com/dp/B087767KNW/ref=twister_B0B1ZSZTWH?_encoding=UTF8&th=1)
- One any type of 3D printer as long as it’s big enough to print my STL files that are in the tutorial’s 3D Printing section. (I use the ELEGOO Neptune 4)
- Any type of 22 AWG wires that are stranded. [(I use these)](https://www.amazon.com/AWG-Stranded-Wire-Kit-Pre-Tinned/dp/B07T4SYVYG/ref=sr_1_2?sr=8-2)
- [Heat Shrink Tubing Kit](https://www.amazon.com/900Pcs-Shrink-Tubing-Industrial-Heat-Shrink/dp/B0B1D19LVW/ref=sr_1_4?sr=8-4)
- [Pin Headers](https://www.amazon.com/Glarks-Connector-Assortment-Stackable-Breakaway/dp/B07CWSXY7P/ref=sr_1_5?sr=8-5)
- [Light Diffuser Sheets](https://www.amazon.com/DMiotech-Correction-Transparent-Translucent-Photo，Film/dp/B0BNNSZSVR/ref=sr_1_6?crid=18MRO88FQ9A29&dib=eyJ2IjoiMSJ9.n51vbGPaVLDRO18RZe-cWRmlGp551NRzCim7YyXpe-X2n1L99BSGFKU5e06FMap9l3kt7KGGDqpzADGRyrSdv5GP7pBAzo0bX2CU1z_Rdik4fUiDvAYFU4UBqlSMXu8pNk9EGKvo4EdOz9LE97Grg19P7hJ1twyqc3NtfSN-0XnC_EfoMW33Xtzwr1uMcFOt3xMshq2-GeuGbVcWOAqRob19vPTJr2ZQ4PAYQoLPpmI.YI55RX-HMdx8aTuAewBx0FGUrHk5dWjJzJ4XaIa7UYY&dib_tag=se&keywords=light%2Bdiffuser%2Bsheet&qid=1732601381&sprefix=light%2Bdiffuser%2Bsheet%2Caps%2C134&sr=8-6&th=1)

## Programming

- [Introduction to Arduino and how to set it up](https://www.youtube.com/watch?v=fJWR7dBuc18&list=PLGs0VKk2DiYw-L-RibttcvK-WBZm8WLEP)
- [How to connect your LED matrix to your Arduino](https://github.com/notX3m/snake/wiki/How-to-Connect-Your-16x16-LED-Matrix)
- [Understand Serial prints](https://www.youtube.com/watch?v=8GX5brSZ_1E)
- [Basic Circuits](https://www.youtube.com/watch?v=CfdaJ4z4u4w&list=PLGs0VKk2DiYw-L-RibttcvK-WBZm8WLEP)
- [Arduino Comments](https://www.youtube.com/watch?v=FxDMlp_GERo)
- How to use [for](https://www.youtube.com/watch?v=OdHzRbR0xHQ), and [while](https://www.youtube.com/watch?v=CITZIv3SmvU) loops
- Understanding of [variables](https://www.youtube.com/watch?v=nPOKOi1jIK0), and [arrays](https://www.youtube.com/watch?v=mBzaoQ3fOvk)
- [Understanding Global and Local variables](https://www.youtube.com/watch?v=8mbyebZwHFc&t=750s)
- [How to use the random function](https://www.youtube.com/watch?v=rmQqDoofxSI)
- [How to use the joystick](https://www.youtube.com/watch?v=B6YEQj4d5WU&t=901s)
- [How to download Fast LED library](https://github.com/notX3m/snake/wiki/How-to-Download-Fast-LED-library)
- [How to use a buzzer with tone command](https://www.youtube.com/watch?v=1_LMAgO14z0&t=561s)

### Here are some fun mini projects to get a better understanding of coding:

1. [Lesson #1: Blinking LED](https://github.com/notX3m/snake/blob/main/snake/Mini_Projects/file_Lesson_%231.ino)
2. [Lesson #2: Lighting up all 256 LEDS with for loops and while loops](https://github.com/notX3m/snake/blob/main/snake/Mini_Projects/file_Lesson_%232.ino)
3. [Lesson #3: How to turn coordinates into the matrix turning on the right LED with functions](https://github.com/notX3m/snake/blob/main/snake/Mini_Projects/file_Lesson_%233.ino)
4. [Lesson #4: Moving a dot on the matrix using a joystick](https://github.com/notX3m/snake/blob/main/snake/Mini_Projects/file_Lesson_%234.ino)

[Here is the code I wrote](https://github.com/notX3m/snake/blob/main/snake/snake.ino). There will absolutely, most definitely be code that you won’t understand. That’s why I made a walkthrough so I can tell you what everything is and does. After you understand what does what you will be able to make simple changes like, changing the speed of the snake, how much length you start with and how much you gain after eating an apple, changing the color of the snake, the tone of the buzzer, and more. ALSO, VERY IMPORTANT, here are some things TODO: Change the program so you can't go back into yourself and die, add a scoring system, and make it so the apples can't spawn on the snake.

## 3D Modeling

- [Onshape Tutorial 1/5](https://www.youtube.com/watch?v=pMWnsHpDlQE&list=PLxmrkna-ixrIQmsPR3MITi4Ru1bnMH4-l)
- [Onshape Tutorial 2/5](https://www.youtube.com/watch?v=GKI2H1mVyGY&list=PLxmrkna-ixrIQmsPR3MITi4Ru1bnMH4-l&index=2)
- [Onshape Tutorial 3/5](https://www.youtube.com/watch?v=BJnG2WM8Jdg&list=PLxmrkna-ixrIQmsPR3MITi4Ru1bnMH4-l&index=3)
- [Onshape Tutorial 4/5](https://www.youtube.com/watch?v=cJMW7pwsqaU&list=PLxmrkna-ixrIQmsPR3MITi4Ru1bnMH4-l&index=4)
- [Onshape Tutorial 5/5](https://www.youtube.com/watch?v=XR1c_3f6TIA&list=PLxmrkna-ixrIQmsPR3MITi4Ru1bnMH4-l&index=5)

## 3D Printing

- [3D Printing ULTIMATE Guide](https://www.youtube.com/watch?v=2vFdwz4U1VQ&t=245s)

[Here are the files I made](https://cad.onshape.com/documents/9ba8b1fbf0100e9132d3b901/w/e6c2d946e5787be4f02c5fd6/e/d9223eccac056e719eba2060?renderMode=0&uiState=6732994d5f85dc4df10b9dd2). If you don’t have any power tools to easily make adjustments to the print, you now know CAD modeling so you can copy the STL files and paste them into your own document and make adjustments.

## Soldering

- [All the basics you need to know about soldering](https://www.youtube.com/watch?v=6rmErwU5E-k)

## Assembly

This is the prototype diagram for assembly
![Prototype Diagram for Assembly](https://github.com/notX3m/snake/blob/b434be114c244104c947170361b4609ca6d87a78/snake/Mini_Projects/Complete%20prototype%20.png?raw=true)

If you are making the snake game portable, make sure you have all the materials. If so, then just wire up the game the same way with the only change being that this one is permanent because you are soldering it. Solder it to the exact same pins. When with that text if the Arduino NANO was soldered correctly by running the code through it. Just make sure that you select the Arduino NANO in Arduino IDE. Then you put the light diffuser sheet, grid, and pressure applier lid. When done it should look something like this.

![](https://github.com/notX3m/snake/blob/main/snake/Mini_Projects/Snake%20playbox.jpg?raw=true)
![](https://github.com/notX3m/snake/blob/main/snake/Mini_Projects/Snake%20playbox%201.jpg?raw=true)
![](https://github.com/notX3m/snake/blob/main/snake/Mini_Projects/Snake%20playbox%202.jpg?raw=true)