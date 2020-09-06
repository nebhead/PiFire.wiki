## Using PiFire
If you've configured the supervisord correctly, the application scripts should run upon a reboot.  Once the system is up and running, you should be able to access the WebUI via a browser on your smart phone, tablet or PC device.  

Simply navigate to the IP address of your device for example (you can usually find the IP address of your device from looking at your router's configuration/status pages). My router typically assigns IPs with prefixes of 192.168.10.XXX.  I'll use examples on my home network here, so you'll see URLs like: http://192.168.10.42  Yours may look different depending on your routers firmware/manufacturer (i.e. 10.10.0.XXX, etc.)

**Note:** It's highly recommended to set a static IP for your Pi in your router's configuration.  This will vary from manufacturer to manufacturer and is not covered in this guide.  A static IP ensures that you will be able to access your device reliably, without having to check your router for a new IP every so often.   

#### The Dashboard
The interface / webui is broken out several pages. The first is the dashboard view where you can check the current status of the grill, and control the modes. Clicking the PiFire logo in the upper left will always take you back to the dashboard from whatever screen you are on.  

![Dashboard](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Dashboard-00.png)

Pressing the hamburger icon in the upper right of the interface, allows you to also access to the other screens.  

Initially you will have three controls at the bottom of the screen.

* **StartUp Mode** (Play Icon) - If you select this mode, you grill begin to start up by turning on the fan, the igniter and will cycle the auger a predefined amount from the settings.json.  The igniter will stay on for the entirety of startup mode which is set to four minutes by default.  Once the time has elapsed, startup mode will end and it the grill should transition to smoke mode.  

* **Monitor Mode** (Glasses Icon) - If you have your original controller running and you want to just monitor the temperatures of the grill and use the meat probes, you can do this by selecting this mode.  This way you can still set/get notifications, or monitor the temperatures of the meat or grill remotely.

* **Stop Mode** (Stop Icon) - The default mode when the system is turned on is stop mode.  In this mode, the grill will not be sampling temperatures and will not be controlling the grill at all. Effectively, the PiFire controller is OFF and you can safely use the original controller.  

After you select startup, you will see the following icons:

* **StartUp Mode** (Play Icon) - This will continue to be displayed for the duration of the startup cycle (4-minutes by default), then should disappear after transitioning to the next mode (smoke mode by default).  

* **Smoke Mode** - In this mode, the smoker will cycle through a predetermined cycle from the settings.json, that is intended to generate smoke.  Just like your original controller, smoke mode isn't trying to hit a temperature target, rather it is running through a fixed cycle of turning on/off the auger to feed more pellets into the firepot.   

![Dashboard](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Dashboard-02.png)

* **Hold Mode** - This mode uses the PID controller (pid.py) developed by dborello for the PiSmoker project.  More details can be found on his blog about how this works.  Basically we use his algorithm to try to hold a specific temperature, by feeding the fire at intervals that are dynamically calculated at the end of each cycle.  It's really very interesting stuff and it can work very well.  I personally am looking forward to tuning this more so that I can keep the temperature closer to a +/-5F hold.   

![Dashboard](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Dashboard-04.png)

* **Shutdown Mode** (Finish Flag Icon) - This mode simply shuts off the auger and keeps the fan running for 60 seconds to burn down some of the remaining pellets.  It's a bit more graceful than just turning off the grill immediately.  Once the controller finishes the shutdown cycle, you'll see the original startup, monitor and stop buttons again.  

**Timer** - Relatively self explanatory, but you can set a timer which will send a notification (if enabled) when it expires.  This timer will be visible at the top of the dashboard while running and can be paused, stopped, started from there.  The timer will also be visible on the history screen for convenience.  

##### A Note on "Safety" Features

PiFire has some basic built in safety features which are configurable in the settings section.

* **Low Temperature Shutdown** - If you're like me, you may have experienced your fire going out in the firepot which leads to the grill dumping it's entire load of pellets into barrel.  This is both a pain to clean up and something that is completely avoidable.  PiFire will check the temperature before startup, after startup and during Smoke and Hold modes to ensure that the temperature never drops below the startup temperature.  If it does, it will immediately stop the grill, and send a notification (if notifications are enabled).  Note that this is not checked during Monitor mode.     

* **High Temperature Shutdown** - Now, I've never had this happen to me, but it might be possible to exceed safe temperature limits in your smoker grill.  During, startup, smoke, hold and monitor modes, PiFire will monitor the temperature to make sure it doesn't exceed the maximum grill temperature set in the settings.json file. If the temperature exceeds these levels, PiFire will immediately stop the grill, and send a notification (if notifications are enabled).

Example of icon that appears in error conditions:

![Dashboard](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Dashboard-06.png)

#### Settings

The settings page has several card sections that can modify the settings/behavior of PiFire.  

**Probe Settings & Probe Profile Editor** - In the Probe Settings you can select the probe profiles that you want to use for the Grill, and the two food probes.  By default, I've included profiles for the probes that I have on hand at home and have been able to find coefficients for from various forums (Heatermeter / Skyperry).  In this card you can also turn on / off the visibility of the probes on the main dashboard.  

The profile editor allows you to modify the existing probe profiles or add your own new probe profile.  If you get add something new or improve upon the default probe profiles, feel free to submit a pull request in the future.  
![Settings](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Settings-00.png)
When adding a new profile, these are the configurable settings:
* _Unique ID_ - This can be really anything, but it should be unique and typically one word or multiple words without spaces so that it's machine readable.  This is used by PiFire to sort the list, identify a profile and load a profile internally.  
* _Name_ - More free-form text field for the human readable name. I've chosen to put dashes between words, but it's probably not necessary.
* _Vs_ - This is the voltage of the source.  Because we're dealing with calculating temperature, precision is important.  Thus, just using 3.3V for the source voltage could throw off the resistor divider calculations, given you a different calculated resistance across the probe.  This could lead to inaccurate temperature readings.  It is highly recommended to use a multimeter to measure the voltage source on the 3.3V rail.  For the defaults in PiFire, I've used 3.28V which is what I measure on my build.  
* _Rd_ - This is the value of your R1 resistor in Ohms in the resistor divider circuit.  As mentioned in the hardware parts list, you should try to get a resistor that has good tolerance to ensure accuracy.  However, if you have resistors that might slightly off, you can modify the value here.  
* _Coefficient's A,B,C_ - These are the coefficient values that are used in the Steinhart-Hart equation which will determine the temperature based off of the resistance of the probe determined above.  This equation is regarded as the best mathematical expression for the resistance - temperature relationship of thermistors.  More information about Steinhart Hart can be found in the [Wikipedia](https://en.wikipedia.org/wiki/Steinhart%E2%80%93Hart_equation) article.  Coefficients can be derived by measuring the resistance of your probe across the operating range of temperature points.  Once you have that data, there are online calculators that can produce the coefficients for you. I used [this](https://www.thinksrs.com/downloads/programs/therm%20calc/ntccalibrator/ntccalculator.html) calculator to determine coefficients for my RTD probe.  Or, as mentioned before, you can lift these coefficients from other projects like [HeaterMeter](https://github.com/CapnBry/HeaterMeter) or [this project by Skyeperry](https://github.com/skyeperry1/Maverick-ET-73-Meat-Probe-Arduino-Library) on GitHub.   

**Pro Tip:** Lot's of wonderfully good information can be gathered from [HeaterMeter's Probe documentation](https://github.com/CapnBry/HeaterMeter/wiki/HeaterMeter-Probes). This is all mostly relevant to this project as well, since the design is basically the same.  

**Cycle Settings** - PMode (Startup/Smoke): PMode is a way to set the auger off time during the Startup and Smoke cycles.  The default value is 2, which will run the auger on for 15 seconds and then off for 65 seconds during a single cycle. Depending on the outside temperature, you may want to decrease this value for colder environments or increase this value for warmer environments.  This helps you dial in the temperature of the smoke cycle so that it is not too high or too low.    
![Settings](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Settings-01.png)

**Cycle Settings** - PID (Hold Mode): To hold a set temperature, PiFire utilizes a PID controller which was designed by [Dan Borello](http://engineeredmusings.com/pismoker/) for the [PiSmoker](https://github.com/DBorello/PiSmoker) project.  For more information about his PID controller, check out his [blog](http://engineeredmusings.com/pismoker/). I am humbled by his work and thus utilized his controller with almost no modification in this project.  
![Settings](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Settings-02.png)

**History Settings** - Miscellaneous settings for the history page.  You can define the number of minutes to display on the chart, so that you can effectively zoom in or out on the data.  You can also define how many datapoints to display on the chart, which can help improve performance when doing auto-refresh.  Basically, PiFire will divide the number of datapoints accross the window of time that you have selected.  Clearing history on startup, will clear the history when startup mode is selected.  This basically starts your cook with a clean slate of data.  The last option is auto-refresh default which will make the chart auto refresh every three seconds, giving you a live view of temperature.  

**Safety Settings** - As mentioned in the Note on Safety features section above, this allows you to define the temperature settings to activate those features.  

* Preventing Firepot Overload - PiFire will sample the grill temperature at the beginning and end of startup to set a safe minimum temperature to operate.  If the grill temperature drops below this temperature, it will stop the grill and send a notification of an error to prevent firepot overload.  
	* _Min Startup Temp_ - If after the startup cycle has completed, the temperature has not exceeded this temperature, the grill will go into stop mode.    
	* _Max Startup Temp_ - If after the startup cycle has completed, the temperature of the grill exceeds this temperature, it will set the minimum safe temperature to this value.  This is to prevent the grill from shutting down pre-maturely if the startup temperature was high.  
* Preventing Grill Overtemp - PiFire will monitor the grill temperature during Smoke, Hold and Monitor modes to ensure that the grill does not exceed the _Max Operational Temp_ setting defined here.  

![Settings](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Settings-03.png)

**Notification Settings** - If you don't want to enable notifications, ensure that all the fields with this section are left blank.  If you want to utilize notifications, you can fill in the information for the notification services that are available.  At the time of publishing, IFTTT and Pushover notifications are supported.  If you currently use one of these services you can setup your appropriate keys and settings to enable them.  

IFTTT requires more configuration on the IFTTT website and is not in the scope of this documentation.  However, the following are valid events:

* Grill_Temp_Achieved
* Probe1_Temp_Achieved
* Probe1_Temp_Achieved
* Timer_Expired
* Grill_Error_00
* Grill_Error_01
* Grill_Error_02
* Grill_Warning

![Settings](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Settings-04.png)

#### History

The history page provides a simple line-graph plot of the current history.  In the upper right hand corner of the history chart card is a trash can icon which will allow you to delete the current history.  You might want to do this if the history file has gotten too big or if you want to start a new cook.  By default, on startup, the history will be erased.  Also in the upper right corner of the chart card is a icon for exporting the data to CSV file.  This is useful for those who might want to look at the data in Excel, or other spreadsheet software.  

The chart itself can be interacted with by hovering (or clicking on) the data points.  Some of the lines/data in the legend will likely have a stikethrough, meaning it is not currently displayed.  You can click those legend items to make them visible on the chart.  Conversely, if you want to make a data-set invisible, simply click the legend item.   

At the bottom of this card is an input box to select the number of minutes you want to see, up to the current time (or time that the data collecting stopped).  This allows you to "zoom-in" to just the last minute or "zoom-out" to view a longer window of time.  

At the bottom of the page is a auto-refresh button to enable/disable 'live' data.  Note that when auto-refresh is enabled, any changes you made to hide/show data in the graph will reset when the data refreshes every three (3) seconds.  Show / Hide states cannot currently be used when in this mode.  Turn off auto-refresh to use the show / hide features of the graph.  

![History](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-History-00.png)

#### Events

This page provides limited history of the events since the system was turned on.  This event history will be cleared on a reboot or, may be erased in the Admin Settings screen.

If debug mode is enabled, it will be displayed underneath the events history card.  Debug information will generally be more verbose than the event history.  Just like the event history, it will be cleared on a reboot or may be erased in the admin settings screen.  It's advisable to only turn on debug mode (in Admin Settings) if you are experiencing problems as this can affect performance of the system.  

![Events](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Events-00.png)

#### Recipes

To be implemented.

#### Admin Settings

In the admin settings page, you can set global settings that will configure the system.  These include turning on debug mode, enabling manual mode, and resetting data for the different components (or ALL with Reset Factory Settings)

![Admin](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Admin-00.png)

Scrolling down further gives you the option to reboot the system or shutdown the system.  

![Admin](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Admin-01.png)

Below these controls, you'll see more information about the system hardware, system temperature, uptime, GPIO Pins, etc.  

#### Adding the App to your Homescreen using Chrome on your Android Phone

If you are an Android person, you are likely to be using Chrome on your phone and can not only setup a link to the web-app on your homescreen, but it also makes the interface look like a native application.  Pretty cool right?  Well here's how you set this up, it's very simple.  

First, navigate to the instance of the application in your Chrome browser on your phone.  Remember, it's as easy as going to the IP address that was assigned to you device.  Then, from the Chrome drop-down menu in the upper right of the screen, select "Add to Home screen".  

![Add to Home screen in Chrome](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Chrome-00.jpg)

Then, when the new dialog box pops up, you will have the opportunity to rename the application, or keep the default.

![Rename the application](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Chrome-01.jpg)

And there you have it, you've not only created a quick link to your web-app, but you've also created a pseudo application at the same time.

![App on Homescreen](https://github.com/nebhead/pifire/blob/main/docs/webui/PiFire-Chrome-02.jpg)

#### Additional Notes on Accessing the Application from Outside your Local Network

Please take the utmost care in considering options for exposing this application outside of your home network. Given that this application has very limited security built-in, anyone that is able to gain access to it directly or indirectly, may be able to control your hardware which could result in damage to your property or even potentially physical harm to someone nearby.  

If you want to have access to this application outside of your home network, and I haven't already convinced you not to do this, then I would recommend setting up a VPN for your local network.  This would allow you to tunnel to your home network and access all of your local equipment with some level of security.  A good, low cost, and dead simple VPN project I would recommend is [PiVPN](http://www.pivpn.io/). 