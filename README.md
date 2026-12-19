# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Image Processing Lab
The Image Processing lab interfaces with the following:

* User LEDs and push buttons of the TI MSP432 LaunchPad
* Adafruit 1.8" Color TFT LCD Display with microSD Card Breakout - ST7735R - [Product Link](https://www.adafruit.com/product/358)

The `img` folder contains the source images (`cat.jpg` and `pikachu.png`). They were converted to the
`cat` and `pikachu` arrays in the CCS project using `tools/image_to_st7735.py`.


## Overview
This lab uses the MSP432P401R LaunchPad to drive a 1.8" ST7735R color TFT LCD over SPI (EUSCI_A3, SPI Mode 0, 4 MHz SCLK). Color images are stored in flash as 16-bit BGR565 arrays and drawn on the LCD, and a Sobel edge detection filter is applied to them on the microcontroller.

For the tasks, `main.c` was modified so that:

* S1 (P1.1) cycles through the original images (cat → Pikachu → cat → ...) with LED1 off
* S2 (P1.4) shows the edge-detected version of the current image with LED1 on
* A second S2 press shows my name on a white background in the upper half and my favorite color in the lower half
* Pressing S2 again goes back to the edge-detected image, and pressing S1 always goes to the next original image

## Components Used
* TI MSP432P401R LaunchPad (1)
* USB-A to Micro-USB cable (1)
* Breadboard (1)
* Jumper wires (8)
* Adafruit 1.8" Color TFT LCD Display (ST7735R) (1)

## Analysis and Results
The LCD tests (character, graphics, and shapes) each showed for about 3 seconds as expected, then the cat image was displayed with the "Current: Original" label.

| Step | LCD | LED1 |
|------|-----|------|
| Startup | Cat, original | Off |
| S2 | Cat, edges | On |
| S1 | Pikachu, original | Off |
| S2 | Pikachu, edges | On |
| S2 again | Name and favorite color | On |
| S2 again | Pikachu, edges | On |
| S1 | Cat, original | Off |

Only one edge buffer (128 x 142 x 2 bytes = 36 KB) fits in SRAM, so the Sobel filter is run on the selected image each time S2 is pressed to show the edges. This causes a short delay before the edge image is drawn. The buttons only respond when first pressed (the previous button status is compared with the current one), so holding a button down does not keep cycling.

The program is stored in flash, so it also runs when the LaunchPad is powered from a USB power source instead of the computer.

![Cat original](img/cat_original.jpg) ![Cat edges](img/cat_edges.jpg)

![Pikachu original](img/pikachu_original.jpg) ![Pikachu edges](img/pikachu_edges.jpg)

![Name and favorite color](img/name_color.jpg)

## Known Issues or Limitations
* There is a short delay before the edge-detected image is drawn, since the Sobel filter is computed every time S2 is pressed.
* The buttons are read every 10 ms with no extra debouncing, so a very noisy press could register twice.
* Only one edge-detected image is kept in memory at a time because of the limited SRAM.
* Names on the name screen are limited to 10 characters each (size 2 characters are 12 pixels wide on a 128 pixel wide screen).

## References
* [MSP432P401R SimpleLink Microcontroller LaunchPad Development Kit User's Guide](https://www.ti.com/lit/ug/slau597f/slau597f.pdf)
* [MSP432P401R Datasheet](https://www.ti.com/lit/ds/symlink/msp432p401r.pdf)
* [MSP432P4xx SimpleLink Microcontrollers Technical Reference Manual (SLAU356I)](https://www.ti.com/lit/ug/slau356i/slau356i.pdf)
* [ST7735R Datasheet](https://www.crystalfontz.com/controllers/Sitronix/ST7735R/)
* [Adafruit 1.8" TFT Display Guide](https://www.adafruit.com/product/358)
* ECE 528/L Lab 6: Image Processing lab manual (Aaron Nanas, Fall 2026)
