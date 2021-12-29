# RGBtoHDMI CDTV Quick Start Guide

Scan the following QR code to get a link to this page:

![](https://github.com/solarmon/RGBtoHDMI-CDTV/blob/main/RGBtoHDMI%20Amiga%20Denise%20CPLD%20FFC%20-%20CDTV%20Video%20Slot/RGBtoHDMI-CDTV-Quick-Start-Guide.png)

https://github.com/solarmon/RGBtoHDMI-CDTV/wiki/RGBtoHDMI-CDTV-Quick-Start-Guide

# Requirements

* A Raspberry Pi Zero, one of:

  - Rasberry Pi Zero **1.3** (No Wireless, No Header)
  - Rasberry Pi Zero **W** (**W**ireless, No Header)
  - Rasberry Pi Zero **WH** (**W**ireless, **H**eader)
  - Rasberry Pi Zero **2 W** (Version **2** **W**ireless) - requires at least **20211224_c97f06a** stable or **beta51** beta release

**Note:** The RGBtoHDMI solution does not use or require wireless, but getting the WH version may be the easiest and most convenient. If there is no header, you will have to source and solder it on yourself.

* Micro SD card
  - for use in the Raspberry Pi for the firmware and for storing screen captures. (**CAPTURE** button to take a screen capture)
  - The RGBtoHDMI Raspberry Pi software takes up less than 50MB of space, so most micro SD card storage sizes will be suitable.

* Mini HDMI adapter/cable
  - The Raspberry Pi Zero has a mini HDMI connector, and this needs to be presented to the outside of the Amiga case.

# Preparing the micro SD card

* Make sure the micro SD card is formatted as FAT32.

* Download the latest Raspberry Pi **stable** firmware from:

https://github.com/hoglet67/RGBtoHDMI/releases

or the **beta** releases from:

https://github.com/IanSB/RGBtoHDMI/releases

At least **20211224_c97f06a** stable or **beta51** beta release is currently required for a **Raspberry Pi Zero 2 W** 

* Unzip the file and copy the whole contents of it to the root of the micro SD card.

# Pi Orientation

Please make sure you orientate the Pi correctly on to the RGBtoHDMI board, otherwise you may damage it.

* If present, remove the M2.5 screw from the hex standoff.
* Mount the Pi facing down on to the Pi header, with the ports facing the face plate.
* Screw back the M.25 screw back to secure the Pi in position.

![](https://github.com/solarmon/RGBtoHDMI-CDTV/blob/main/RGBtoHDMI%20Amiga%20Denise%20CPLD%20FFC%20-%20CDTV%20Video%20Slot/Installation/RGBtoHDMI%20CDTV%20-%20Pi%20Orientation.JPG)

# JP1 Jumper

The **JP1** jumper is **optional**. When jumpered/connected it connects the **5V** rail coming over the FFC flex cable. The board normally gets its 5V source from the Video Slot connector.

It useful to use JP1 for testing the board without having it seated in the Video Slot.

# Installation

## Denise Breakout Board

* Remove the Denise chip using an appropriate chip remover tool.
* Put the Denise chip in to the Denise breakout board, making sure the orientation is correct - the notch should be on the end opposite the FFC connector.
* Insert the Denise breakout board on to the Denise socket, making sure that the FFC connector end is facing the rear of the CDTV.  

![](https://github.com/solarmon/RGBtoHDMI-CDTV/blob/main/RGBtoHDMI%20Amiga%20Denise%20CPLD%20FFC%20-%20CDTV%20Video%20Slot/Installation/RGBtoHDMI%20CDTV%20-%20Installation%20-%20Denise%20Break%20and%20Flex%20Cable%20-%20Side.JPG)

* When connecting the FFC Flex cable to the FFC connector the **blue** side of it must be facing **up**.
* Make sure the flex cable runs under the CDROM ribbon cable.

![](https://github.com/solarmon/RGBtoHDMI-CDTV/blob/main/RGBtoHDMI%20Amiga%20Denise%20CPLD%20FFC%20-%20CDTV%20Video%20Slot/Installation/RGBtoHDMI%20CDTV%20-%20Installation%20-%20Denise%20Break%20and%20Flex%20Cable%20-%20Rear.JPG)

## RGBtoHDMI CDTV Board

* Remove the existing Video Slot board - unscrewing any existing screws holding it in.

* Before inserting the main board, you might find it easier to connect the FFC flex cable first.

![](https://github.com/solarmon/RGBtoHDMI-CDTV/blob/main/RGBtoHDMI%20Amiga%20Denise%20CPLD%20FFC%20-%20CDTV%20Video%20Slot/Installation/RGBtoHDMI%20CDTV%20-%20Installation%20-%20Main%20Board%20Flex%20Connection.JPG)

* When inserting the RGBtoHDMI board, make sure it is inserted in to the plastic guide slot on each side.

![](https://github.com/solarmon/RGBtoHDMI-CDTV/blob/main/RGBtoHDMI%20Amiga%20Denise%20CPLD%20FFC%20-%20CDTV%20Video%20Slot/Installation/RGBtoHDMI%20CDTV%20-%20Installation%20-%20Main%20Board%20Insertion%20-%20Guide%20Slot.JPG)

![](https://github.com/solarmon/RGBtoHDMI-CDTV/blob/main/RGBtoHDMI%20Amiga%20Denise%20CPLD%20FFC%20-%20CDTV%20Video%20Slot/Installation/RGBtoHDMI%20CDTV%20-%20Installation%20-%20Main%20Board%20Insertion.JPG)

* Be careful to make sure all of the flex cable is inside, so that it does not get pinched and damaged when pushing the RGBtoHDMI board all the way in.
 
![](https://github.com/solarmon/RGBtoHDMI-CDTV/blob/main/RGBtoHDMI%20Amiga%20Denise%20CPLD%20FFC%20-%20CDTV%20Video%20Slot/Installation/RGBtoHDMI%20CDTV%20-%20Installation%20-%20Main%20Board%20Flex%20Cable.JPG)

* Push the RGBtoHDMI board all the way in and you should feel it seat into the Video Slot connector. Secure the board with the two original screws, if they exist.

![](https://github.com/solarmon/RGBtoHDMI-CDTV/blob/main/RGBtoHDMI%20Amiga%20Denise%20CPLD%20FFC%20-%20CDTV%20Video%20Slot/Installation/RGBtoHDMI%20CDTV%20-%20Installation%20-%20Complete.JPG)

# CPLD Recovery Menu

**This step is required only if the CPLD chip has not already been programmed.**

If the CPLD chip has not been previously programmed, when you boot up the Pi (with HDMI connected) you should see the CPLD Recovery screen appear.

![](https://github.com/solarmon/RGBtoHDMI/blob/main/CPLD/CPLD-Recovery-Menu.jpg)

Note: Sometimes the recovery menu does not appear (screen is blank) you need to reboot again until it does appear. However, sometimes it can still stay blank even after a reboot. **BUT you can still program it by doing the button menu actions blindly.**

• You should see the CPLD Recovery screen.
* Use **UP** and **DOWN** buttons to highlight `6-12_BIT_RGB_CPLD_v92` (or `6-12_BIT_RGB_CPLD_v94` in newer versions)
* **SELECT** button press to select `6-12_BIT_RGB_CPLD_v92` (or `6-12_BIT_RGB_CPLD_v94` in newer versions)
* **SELECT** button select again to confirm

It should cycle through these different actions:
- Erasing
- Programming
- Verifying
- Reboot

Once the CPLD chip is programmed, you can now proceed with the initial setup and configuration.

# Profile selection

By default, the RGBtoHDMI does not have the right profile for use in an Amiga. You need to make sure the `Amiga` profile is used.

Press the **MENU** button to access the OSD menu.

* In the OSD menu, use **DOWN**/**UP** buttons to got to **Profile**.
- **SELECT** button press to select **Profile**. 
- **DOWN**/**UP** buttons until it changes to `Amiga`. (Default is `Acorn Electron`, so it should be the next one).
- **SELECT** button to go back up the OSD menu.

# Auto Calibrate Video Settings

Even when the correct **Amiga** profile is used, it is may not be calibrated for your Amiga. An auto calibration is required.

 - In the OSD menu, use **DOWN**/**UP** buttons until you get to "**Auto Calibrate Video Settings**" 
 - **SELECT** button to select it.
 - **SELECT** button again to confirm.

# Save configuration

Make sure the changes have been saved to your Raspberry Pi.

- In the OSD menu, Use **DOWN**/**UP** buttons until you get to "**Save Configuration**"
* **SELECT** button press to select "**Save Configuration**"
* **DOWN**/**UP** buttons to get to 'Return' and long press to exit the OSD menu.

# Serial Output

There is a Serial Output port that can be used to get debug status and information from the RGBtoHDMI firmware. This info can be used when submitting a support ticket. 

The port uses standard 2.54mm pitch header pins, and you can connect to them using Dupont connectors.

Even though the serial output port provides **+5V**, **GND**, **TX** and **RX** pins, you really only need to connect to the **TX** pin and set the serial baud rate to **115200**.

# Issues and Support

If you have any issues with the initial setup and use of this RGBtoHDMI board then please raise a ticket at:

https://github.com/solarmon/RGBtoHDMI-CDTV/issues