So you want to make it yourself, awesome!  

You'll need a few things beforehand though:  
* Soldering iron and solder  
* Components, see the parts list below  
* The PCB for the mod
* A Microchip PIC microcontroller programmer, used for flashing the firmware

There's a huge advantage in making your own. You can modify the reset combination to your liking.

## Parts list:  

Only two components needed for this mod: the microcontroller and **one** capacitor.  
\***Note:** Digikey links are for reference. Go to your electronics supplier of choice.  
1x [16F18325; 14-SOIC package](https://www.digikey.be/product-detail/en/microchip-technology/PIC16F18325-I-SL/PIC16F18325-I-SL-ND/5323625)  
1x [0.1µF 16V; 1206](https://www.digikey.be/product-detail/en/w-rth-elektronik/885012208030/732-8097-1-ND/5454724) **or** [0.1µF 16V; 0805](https://www.digikey.be/product-detail/en/w-rth-elektronik/885012207045/732-8045-1-ND/5454672) **or** [0.1µF 16V; 0603](https://www.digikey.be/product-detail/en/samsung-electro-mechanics/CL10B104KO8NNNC/1276-1005-1-ND/3889091) package  

\***Note:** Capacitor smd sizes:
* 1206 = 0.125 in × 0.06 in | 3.2 mm × 1.6 mm  
* 0805 = 0.080 in × 0.05 in | 2.0 mm × 1.25 mm  
* 0603 = 0.060 in × 0.03 in | 1.6 mm × 0.8 mm  

If you don't have a lot of experience soldering I recommend going for the 1206.  


## PCB  

To make the PCB you can go to your PCB manufacturer of choice, but I'll be showing the settings for a JLCPCB order:  
Be aware that this is **NOT** lead-free, unless you change that option.  
  
![JLCPCB settings](https://camo.githubusercontent.com/474fc647fabbd12b86b75a2158071ab13f2add03/68747470733a2f2f692e696d6775722e636f6d2f6130554b506f592e706e67)

Assemble the PCB with the two parts and you're ready for flashing the firmware.

## PIC microcontroller programmer

At the time of writing I'm using a [PICKit3](https://www.microchip.com/Developmenttools/ProductDetails/PG164130) from Microchip, but [PICKit4](https://www.microchip.com/developmenttools/ProductDetails/PG164140) is already out. There are other, maybe cheaper alternatives but I'll let you decide which one you want. As long as it can flash the PIC16F18325.  

If you're going to use a PICKit, then you'll need the [Integrated Programming Environment (IPE)](https://www.microchip.com/mplab/mplab-integrated-programming-environment) tool from Microchip.  
You can find the IPE tool by downloading the [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide).

To flash the firmware (hex file) into the microcontroller you need to connect the PCB to the PICKit3.  
The backside of the PCB has five connection that match Microchip's In-Circuit Serial Programming (ICSP) pinout.  
![pcb backside](https://github.com/pyroesp/PlayStation-1-Reset-Mod/blob/master/pictures/mod/pcb%20-%20bottom.png?raw=true)  

![PICKit3 pinout](https://i.imgur.com/ANd5X2A.png)  

Then connect the PICKit to the PC. The driver should have been installed when installing MPLAB X.  
You can set IPE to an advanced mode. In this mode you get many more options.  
There are three options you need to set in the power menu:
* Set the VDD voltage to 3.5V 
* Power target circuit needs to be set  
* Set the programming mode to high voltage mode  

![IPE settings](https://camo.githubusercontent.com/76242e72ac9458de73179028b24da5f79004369e/68747470733a2f2f692e696d6775722e636f6d2f376a397a6171662e706e67)  

On the 'main menu' you can connect the PICKit if it's not done automatically.  
The device should be set to PIC16F18325.  

Lastly you just need to select the firmware file and program it.
