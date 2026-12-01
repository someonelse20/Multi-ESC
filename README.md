# Multi-ESC

![3d image](images/3d-1.png)

A custom drone ESC to control four brushless motors at once. It also provides 3.3v output at 5A. The ESC should be able to handle 120A (30A on each driver) with at least 25v but this is still untested. To flash the MCUs, press the boot button put them into boot mode, then flash them over UART with the pads on the back of the board. This is one of my projects to try to make a drone from scratch.

## Root Schematic
![Root Schematic](images/schematic-final.png)

## Driver Schematic
![Driver Schematic](images/driver_schematic-final.png)

## PCB
![PCB](images/pcb-final.png)

## BOM
The BOM is located in production/BOM.csv and production/DigiKeyBOM.csv for ordering the parts from DikiKey. Alternatively the DigiKey BOM can be found [here](https://www.digikey.com/en/mylists/list/6IF22QFQMQ)

| Item                   | Price    | Notes                                    |
|------------------------|----------|------------------------------------------|
| DigiKey Parts          |  108.50  | -                                        |
| DigiKey Shipping       |  8.49    | UPS Ground                               | 
| DigiKey Tax/Tarrif     | ~28.59   | Estimate                                 | 
| JLCPCB PCB Fabrication |  32.90   | Includes Engineering Fee for large board |
| JLCPCB PCB Stencil     |  3.10    | -                                        |
| JLCPCB Shipping        | ~13.70   | Global Standard Direct Line, Estimate    |

### Total: ~$195.28

A margin of error should be used to give a total of $200-210.

