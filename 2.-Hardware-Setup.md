## Hardware Configuration

### The Parts List
The parts list and setup:

* **Raspberry Pi Zero W** - Technically any Raspberry Pi with WiFi will do fine, but for this application a Raspberry Pi Zero W works really well and is the right price.
* **4-Channel Relay** - Needed for controlling all of the 120V outputs (Fan, Auger, Igniter, Power) [Amazon Link](https://www.amazon.com/JBtek-Channel-Module-Arduino-Raspberry/dp/B00KTEN3TM)
* **Resistors** - (3x) 10k ohm resistors for grill RTD and meat probes resistor divider.  You may want to consider getting some decent quality tolerance resistors for this given that accuracy is important.  I managed to source some pretty accurate dividers. (1x) 330 Ohm resistor for power selector switch.    
* **Micro SD Card** - Greater than 4GB is probably good.  
* **120V AC to 5VDC Power Supply** - In this particular case it's a 5V5A output which can be connected to the relay as well! [Amazon Link](https://www.amazon.com/gp/product/B07B111B7Y)
* **SSD1306** - Standard 1" OLED display.  It's pretty tiny, but it does the job and it can be found very cheap if you are willing to order direct from China. [Amazon Link](https://www.amazon.com/UCTRONICS-SSD1306-Self-Luminous-Display-Raspberry/dp/B072Q2X2LL)
* **ADS1115** - Popular I2C based 16bit Analog to Digital Converter.  [Amazon Link](https://www.amazon.com/conversor-anal%C3%B3gico-desarrollo-amplificador-unidades/dp/B082QX1RDV)
* **Molex Connectors** - This is a super critical to making this a seamless integration of the controller.  This basically allows you to easily plug into the existing connections on the smoker.  I would highly recommend purchasing a wire crimping tool, and watch some youtube videos to understand how these connectors work.  Careful not to trim too much off of the leads so that they do not slide through the connector.  [Amazon Link](https://www.amazon.com/gp/product/B074G5PQHL)
* **2.5mm Mono Audio Jack** - Your mileage may vary with these and thus I am not putting any links to recommendations here.  These are used for the meat probes, but I've found the quality of these jacks can be generally very poor.  In some cases, the plugs will not stay put in the jacks, so you may have to do some tweaking of the mechanical bits to get them to stay.  If anyone has a good reliable source for these, I'd happily provide a link here.  
* **RTD1000 Traeger Temp Probe** - I decided to use a completely separate temperature probe for the actual pit temperature because I was too lazy to implement a solution to use the existing temperature probe.  I'll provide a link to Amazon here, but you can also order much cheaper versions of the same thing on Ebay.   [Amazon Link](https://www.amazon.com/QuliMetal-Temperature-Replacement-Traeger-Thermostat/dp/B07JYYBVQ7)

### Hardware Schematics

Let me first say that I am not a hardware engineer by trade and thus there may be mistakes in what I'm providing here.  I would encourage you to use this as a guide, but know that it isn't perfect by any means.  Do let me know if there are any improvements that you can see for this.  

![Raspberry Pi Wiring](https://github.com/nebhead/pifire/blob/main/docs/PiFire-PiSide-Schematic.png)

To ease the wiring, I had a simple PCB printed. If you are so inclined, I've made it available here: https://easyeda.com/nebhead77/pifire

This PCB allows you to plug the ADS1115 into the header on the right side of the board with no additional wiring.  It's definitely not necessary, but it makes wiring / soldering just a little bit easier.  In the future, I may consider to redesign this as a "HAT".  

![Layout](https://github.com/nebhead/pifire/blob/main/docs/PiFire-PCB-Layout.png)

Here's a 3D-View of the board.  

![3D-View](https://github.com/nebhead/pifire/blob/main/docs/PiFire-PCB-3DView.png)

And here's a picture of the real thing all built out.

![Built PCB](https://github.com/nebhead/pifire/blob/main/docs/photos/HW-PCB-Assembled.jpg)

The following is a rough schematic of the relay side of the of the design. Basically this is what allows you to control the Fan, Auger, Igniter and Power as well as switch between the existing controller and the PiFire controller via software.

Note that wire colors may vary with different models of grills. I've tried to use the standard wire colors here that you may actually see, but if you've swapped out any components or have a newer/older version they may be different.  

![Relay & Power Wiring](https://github.com/nebhead/pifire/blob/main/docs/PiFire-Relay-Schematic.png)

### Raspberry Pi GPIO / PIN Mapping

__Relay Control (defined in common.py):__
* **GPIO 4** - Power (controls power to the outputs, between the existing controller and the PiFire controller)
* **GPIO 14** - Auger Relay - Controls the Auger on/off.
* **GPIO 15** - Fan Relay - Controls Fan on/off.
* **GPIO 18** - Igniter Relay - Controls Igniter on/off.

__Switch Input (defined in common.py):__
* **GPIO 17** - Switch Input for system on/off

### The Hardware in Pictures

Sometimes it's helpful to see the entire project laid out in picture form, so I've tried to put together some helpful pictures.  

Here's a diagram showing all of the major components in the project box and how I laid them out.  Certainly, you can do this differently but this was how I did it.  Much hot glue and electrical tape was used.  Please don't judge.

![HW Photo Diagram](https://github.com/nebhead/pifire/blob/main/docs/photos/HW-Full-07.jpg)

I'm not sure about other brands, but Traeger designed their Texas grills with handy Molex connectors for everything that hooks up to their controller.  It makes the electronics underneath extremely serviceable and allows us to rather seamlessly connect our project in between.

![HW Photo Diagram](https://github.com/nebhead/pifire/blob/main/docs/photos/HW-Molex-Igniter.jpg)

The following is a picture of the project from the outside.  You can see that the OLED is mounted to the front of the box which has a clear lid.  I put a piece of white plastic in the front to hide the electronics inside.  The wiring with the molex connectors is fed through the bottom of the box to underneath smoker pellet box where all of the connections can be made.  I've zip-tied the wires together, tucked them up in side the pellet box area, and made it nice and tidy.  

![HW Photo Diagram](https://github.com/nebhead/pifire/blob/main/docs/photos/HW-Full-05.jpg)

On the bottom of the  project box, I have drilled decent sized hole and installed a rubber grommet (to protect the wires) for all of the 18AWG wiring to be routed through.  There are quite a few wires coming out, so it's good to give yourself some space, but maybe not too much given that your grill may exposed to the elements outside.  It should be snug.

I also have an optional power switch down here, that is a normally closed momentary switch.  This wired between the 5V power supply and the Raspberry Pi so that I can do a hard power-cycle when necessary.  Or if the Raspberry Pi is off, a power cycle will boot it up again.  

![HW Photo Diagram](https://github.com/nebhead/pifire/blob/main/docs/photos/HW-Full-03.jpg)

Around to the side facing the user (in my configuration), you'll see we have rather large selector switch which is used to select whether you are using the original controller (OFF) or the PiFire controller (ON).  

Below this, are two 2.5mm mono jacks for plugging in your two meat probes.  These were a bit fiddley to install, but I managed to hotglue them in place on the inside - and they feel really solid.  *EDIT:* I've removed the hotglue for the 2.5mm mono jacks and replaced it with copious amounts of superglue.  With temperatures rising above 100F here in Northern California, the hot glue softened too much to be mechanically sound.  Some day I might have to come up with another solution, but for now, super-glue is doing the trick.

![HW Photo Diagram](https://github.com/nebhead/pifire/blob/main/docs/photos/HW-Full-02.jpg)

A few more photos can be found in the [/docs/photos](https://github.com/nebhead/pifire/blob/main/docs/photos) folder of this repository if you are interested in seeing more.  
