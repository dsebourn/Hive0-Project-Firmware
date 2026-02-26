# Reference Docs for the Hive0 project

This document is for contributing builders of the Hive0 project, custom MeshCore firmware for a custom handheld device. Use this as a resource for hardware documentation (quickstart guides & datasheets), assembly instructions, and device firmware flashing & testing.

## QUICK LINKS FOR MESHCORE

- [About MeshCore](https://meshcore.co.uk/about.html)
- [MeshCore FAQ](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md)
- [Common MeshCore supported devices](https://meshcore.co.uk/get.html), if you want something that works out of the box. A lot of other devices support MeshCore, such as the Lilygo T-Echo. The complete list of devices can be found on their [Flasher](https://flasher.meshcore.co.uk/) web page.
- [MeshCore map](https://meshcore.co.uk/map.html) helps you find Repeaters & public nodes around you.
- [MeshCore GitHub](https://github.com/meshcore-dev/MeshCore) repo is where you find all the current open source meshcore code. This is what our build's firmware is based on.
- [MeshCore Discord](https://discord.gg/BMwCtwHj5V)

## PARTS LIST
1. Base - RAK19001
2. Core - RAK4631 (includes LoRa & BLE antennas)
3. Real Time Clock (RTC) - RAK12002
4. Display - RAK14001 (E-Paper Screen) or Adafruit 1.9" TFT Display
5. Interface - CardKB Micro Keyboard
6. Power Supply - 1000mAh LiPo battery + direct USB-C power supply
7. Battery Supply Cables - Wisblock accessory, allows a plug-in connection to the Rechargable Battery slot on the RAK19001. 

### ABOUT THE CORE -- RAK4631
This device packs a punch. It contains the MCU (microcontroller) which is an nRF52 type, specifically the MCU model is nRF52840. This is important, as a major competing microcontroller that you may hear about is ESF-32, these MCUs think differently.
The RAK4631 also contains a radio transciver chip. This is the SX1262 LoRa Chip which is what is doing the brunt work of our device to transmit and receive radio messages on the mesh.
The RAK4631 also contains BLE 5.0, which is helpful for testing, but Bluetooth won't be in use for the final build (we will simply remove firmware support for BLE while leaving the antenna attached).

### LINKS FOR PARTS
- [RAK19001 Quickstart Guide](https://docs.rakwireless.com/product-categories/wisblock/rak19001/quickstart/)
- [RAK19001 Datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak19001/datasheet/)
- [RAK4631 Quickstart Guide](https://docs.rakwireless.com/product-categories/wisblock/rak4631/quickstart/)
- [RAK4631 Datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak4631/datasheet/)
- [RAK12002 RTC Quickstart Guide](https://docs.rakwireless.com/product-categories/wisblock/rak12002/quickstart/)
- [RAK12002 RTC Datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak12002/datasheet/)
- [RAK14000 E-Paper Screen Quickstart Guide](https://docs.rakwireless.com/product-categories/wisblock/rak14000/quickstart)
- [RAK14000 E-Paper Screen Datasheet](https://docs.rakwireless.com/product-categories/wisblock/rak14000/datasheet/)
- [CardKB Micro Keyboard Quickstart Guide](https://docs.cirkitdesigner.com/component/05d4dab7-65ae-4a86-a9a5-875f1209fee8/cardkb)

## ASSEMBLY 101

### THE BASICS

[Wisblock Assembly Quickstart Guide](https://docs.rakwireless.com/product-categories/wisblock/quickstart/)
Wisblock devices are comprised of three main components:
1. Base - This is the carrier of all other components, its the main board that everything gets mounted to.
2. Core - This is your microcontroller, its a processing center that it has compute, memory, and other capabilities.
3. Modules - These are any IO (input/output) interface or other sensor gadgets that connect to the base.
4. Power - Can be supplied in a variety of ways. This base supports 4 different methods of power supply: Rechargable LiPo battery, Non-rechargable replacable batteries, Solar Pannel power supply, and direct power supply through the USB-C.

Theres a few things we gotta do with the smaller modules before we put it all together, how that works is described in the sections below.

### CARD KB INSTALL
Wisblock is like legos, the pieces snap on. Though, we will have to solder the keyboard wires directly to the board. Its best if you probably solder the connection first, before you assemble the rest of the board (so your other modules don't get in the way when trying to soldier).
1. The keyboard comes with the 4-cable I2C connector already plugged in. Unplug it from the board (its stiff, but will pull out, there's no tabs holding it in place), this will make soldering easier.
2. On the opposite end from where ytou just unplugged the wiring, cut the connector off and strip back the cables to expose the wire.
3. Solder the wires to the board's J11 I2C header connections in the configuration noted by the below table (the column of RAK19001 I2C refers to four I2C slotsexposed on the base. These labels are also written on the underside of the board.)

| CardKB Name | Wire Color | RAK19001 I2C |
|---|---|---|
| GND | Black | GND |
| VCC (3.3v) | Red | VDD |
| SDA | Yellow | I2C1_SDA |
| SCL | White | I2C1_SCL |

### E-PAPER DISPLAY ASSEMBLY
The display comes in three pieces: The display itself, a 3-button interface, and the driver board.
Follow the device's assembly instructions carefully.
1. To connect the button interface to the driver board, lift the smaller single connector tab, slide in the 3-button ribbon (copper trace side down) and snap the pressure tab shut. [See here.](https://docs.rakwireless.com/product-categories/wisblock/rak14000/quickstart/#connecting-the-e-paper-and-the-three-pushbutton-switch)
2. To connect the display to the driver board, select either of the two larger connectors (my preference was on the underside of the driver with the copper trace UP), lift the tab and insert the ribbon. The copper trace should face inward towards the driver board with either orientation (if on the top then facing down, and if on the bottom then facing up).

### THE LIPO BATTERY MODIFICATION
The LiPo battery is Lithium Polymer, a type of lithium ion battery that uses solid polymer electolyte rather than a liquid lithium salt. We note this type of battery over any other lithium ion kind because these are the kinds often used in heandheld phones and drones, useful for being light weight and easy to manufacture (cheap!). They can still expand and overheat like any other LI battery.

**The rechargable battery given in the parts list doesnt have the right connecter by default**. We need to cut the end off the connector it comes with, and solder on the separate connector cables we bought. [This will then let the battery be plugged in.](https://docs.rakwireless.com/product-categories/wisblock/rak19001/datasheet/#battery-connectors). **NOTE that the LiPo connector is the one closer to the edge of the RAK19001 board**, while the non-rechargable battery connector is away from the edge. This build doesn't include non-rechargable batteries, but you can easily add support for it if you get a 2xAAA Battery carrier.

You can soldier the battery to the connector, but don't plug it in yet. You'll want to use the USB-C cable from your computer to supply power while you flash the firware onto your device. Once the firmware is loaded, disconnect the USB-C and plug in the battery.

### PUT IT ALL TOGETHER LIKE LEGOS
Connection Instructions (dont forget to use the tiny screws to secure the modules to the base):
1. Put the RAK4631 Core in the RAK19001 base's noted "CPU" slot.
2. Put the RAK12002 RTC in the "SENSOR SLOT A" position.
3. Put the RAK14001 E-Paper display in "IO SLOT A". If you assembled the display following my preference, the screen should be face up.
4. Plug in the Card KB to the wires you just soldiered.
5. Don't plug in the LiPo battery until you've flashed firmware onto your device, just use your computer's USB-C for power supply until then.

## FIRMWARE
This is the actual program that will get loaded onto your device. I am still working out the kinks of building custom firmware to support the Hive0 project, but for the time being, you can test your device's basic meshcore functionality using the standard RAK4631 firmware and interfacing with the device via bluetooth using your phone as the controller (download the MeshCore app). Simple testing instructions are below.

### TESTING THE DEVICE
To flash firmware onto the device, you'll need to follow a few steps below. To do this, its helpful to know whats happening with the software->device transfer. In embedded systems, a device cannot be loaded with new firmware until it enters "DFU" (Device Firmware Updater) mode. Our build has a special method to do this (explained in the steps below), though other devices can do this through the Chrome webbrowser. Once the device is in DFU mode, we can upload our firmware. The firmware is essentially just a packet of binary data, 1's and 0's, which translate to electrical, mechanical, and digital instructions given to the device's onboard memory.

#### FLASH THE FIRMWARE
1. Make sure the RAK19001's power switch is pushed down / towards the edge of the board (the other way switches to non-rechargable battery power and doesn't play nice with the USB-C power supply).
2. Plug in your build to your computer via USB-C.
3. There is a tiny button on the RAK19001 base, on the edge of the board to the right of the USB-C connector, double-press the button. If you did it right, your computer should make the sound like you connected a new device, and the RAK19001 should show a solid green LED.
4. Go to MeshCore's flasher website [https://flasher.meshcore.co.uk/](https://flasher.meshcore.co.uk/) and search "RAK 4631" and click it.
5. Click "Companion Bluetooth"
6. Click "Erase Flash" to ensure the device is clear and ready. There should be a popup that says the website "wants to connect to a serial port", select your device and click "connect". If you arent sure which device is yours, unplug it and plug it back in, observe which one vanishes and returns.
7. The erase should proceed and a confirmation popup will appear. If some error occured, refresh the page and manually enter DFU mode on the board again (step 3) before proceeding with repeating step 6.
8. Now click flash, select your device again from the popup, click "connect", and you should see the "Flashing" in progress page. Let it do its thing. It should say "Flashing Complete".
#### CONTROL VIA PHONE APP
9. Open your phone, make sure bluetooth is turned on, and open the MeshCore app once downloaded.
10.  Click "Connect" in the top right corner, and select the MeshCore device that appears (it will have a unique ID).
11. The app will ask you for a pin. Since this test firmware doesn't support our E-paper screen, the device can't initialize a display so it sets the default PIN code to "123456".
12. Now that you're connected, we have to fix 3 settings: 
    A.    Click the gear icon, and under "Radio Settings" select "Choose Preset", pick the "USA/Canada" option and click the Checkmark in the top right. Now your device should be set to broadcast on 910.525MHz / SF7 / BW62.5 / CR5 -- DON'T CHANGE THESE (repeaters need this exact setup to use them).
    B.    Scroll down to "Contact Settings", and clock "Auto Add Selected" and un-check all four options. Without this, any device that your device picks up will be logged as a "contact" and that can be unhelpful if you have a specific list of contacts you message... Click the checkmark to save that setting as well. 
    C.    Navigate to "Channels" > "Public", and click on the 3-dots options in the top left, and select "Notifications". Change this to "Mentions Only". It will save you sanity in the public channel lol.
13. Now, go back to the main menu and click the little radio icon to the left of the gear, and select "Advert - Flood Routed". This is how you get repeaters in your area to know that you exist and is a necessary step in using the mesh.
14. If you have repeaters close enough to you, they will pick up your signal. Now you can go to the "Channels" tab, select "Public", and chat with folks on the open mesh.

### KNOWN ISSUES WITH TESTING THE BUILD
This build isn't perfect yet. The default antenna that comes with the device utterly sucks, so you need some sort of adapter for the Blade Antenna! That will boost your range big time. Meanwhile, I discovered that a spare adapter I had (one that doesn't work with the Blade Antenna) actually works with the Baofeng UV-5R antenna! My transmit range using the Baofeng radio antenna still seems a bit weak, and I will need to experiment with it -- might need to just position it differently in my home to be able to reach a repeater.

Another issue is that other repeaters and radios on the MeshCore net can be a bit slow to recognize your there, and if youre in & out of signal, you may not see new messages until a repeater hits you with an update (assuming the repeater has heard what you missed).

As soon as I have working firmware that uses our specific build, I will share new instructions on how to install that (the instructions won't use MeshCore's flasher website sadly).