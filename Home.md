# ![Icon](https://github.com/nebhead/PiFire/blob/main/static/img/launcher-icon-1x.png) PiFire
## Raspberry Pi Zero W based Smoker Grill Controller using Python 3 and Flask/Gunicorn/nginx
*Also uses Bootstrap 4 (http://getbootstrap.com/) w/jQuery and Popper support*

***Note:*** *This project is continuously evolving, and thus this readme will likely be improved over time, as I find the inspiration to make adjustments.  That being said, I'm sure there will be many errors that I have overlooked or sections that I haven't updated. This project is something I've done for both fun and for self-education.  If you decide to implement this project for yourself, and run into issues/challenges, feel free to submit an issue here on GitHub.  However, I would highly encourage you to dig in and debug the issue as much as you can on your own for the sake of growing your own knowledge.  Also, I have a very demanding day job, a family, and lots of barbeque to make - so please have patience with me.*

***Warning:*** *The creator of this project takes no responsibility for any damage that you may do to your personal property including modifications to your smoker grill if you choose to use this project.  The creator also takes no responsibility for any resulting harm or damages that may come from issues with the hardware or software design.*  ***This project is provided for educational purposes, and should be attempted only by individuals who wish to assume all risks involved.***


### Introduction
This project was inspired by user dborello and his excellent PiSmoker project (http://engineeredmusings.com/pismoker/ and https://github.com/DBorello/PiSmoker).  I encourage you to check it out and get a rough idea of how this all works.  This particular project was built around a Traeger Texas smoker grill platform, but should work for most older Traeger models (or other brands with similar parts like the older Pit Boss) built with similar parts (fan, auger, and igniter).  I've built the code in a way to be somewhat modular & extensible such that you can replace the grill platform with your own specific platform instead.  Newer Traeger grills with their newer wifi enabled controllers have DC components (instead of the AC Fan / Auger) and aren't covered by this project.  

Just as with the PiSmoker project, I had a few goals in mind.  I also wanted to have tighter temperature controls, wireless control, and plotting of the grill / meat temperatures.  In addition, I wanted to design this project such that original smoker controller could be used if needed.  This way, if I wanted to, I could use my controller as a monitoring device for temperatures instead of controlling the temperature and leave that up to the original controller.  Basically, it was my fallback plan in case my project didn't work out, or if I wanted to do a quick cook on the Traeger without using the fancy GUI.  

I made some other choices that diverged from the PiSmoker project as well.  

1. I've decided to use a Raspberry Pi Zero W, to both improve the compact nature of the controller and to provide in-built WiFi support.  It seems that that Pi Zero has enough horsepower to do what we need here.  And it's small enough to fit inside most small project boxes.
2. I'm using Flask to provide a WebUI framework for the application.  Firebase was a good solution at the time, but given that it's not longer usable, I've created the web based interface to be used from a mobile device, tablet or computer.  
3. Instead of using the MAX31865 RTD ADC, I'm using an off the shelf ADC solution based on the ADS1115 device which seems to be readily available on sites like Amazon and Adafruit.  It also supports I2C, which makes the hardware design easier in my humble opinion. This does make the code a little more fiddley, because we will need to find and use coefficients for each probe type and the Steinhart-Hart formula to calculate temperatures reasonably accurately. Many thanks to the HeaterMeter project for providing inspiration on both the hardware and software implementation. (https://github.com/CapnBry/HeaterMeter)
4. Instead of using the LCD Display from Adafruit, I'm using a cheap and ubiquitous OLED device (SSD1306) that I happened to have on hand already.  It also supports I2C, so again less hardware design necessary to get things designed into the project.  It also can be supported via either the Adafruit Python libraries or the Luma Python libraries (which I used for this project).  This display is frankly very small and someday, I may consider upgrading to something a bit larger, but for now, I'm reasonably happy.  
5. As mentioned above, since this thing sits along side the existing controller, I designed this to use more relays to allow for selecting between the two.  This certainly can be modified to ignore the existing controller altogether, but I didn't want to be without my grill while I fiddled with this project.
6. Another software choice was to modify the OS install such that the /tmp folder is RAM.  This way, I can store much of the history and control data in memory instead of writing to the flash device constantly and causing it to wear out.  Luckily, this is a pretty simple prospect with Rasperry Pi OS and is handled in the setup below.  

What I did keep from dborello's project was the PID controller which was the heart of the project.  This file is largely untouched from his project intentionally so that I could retain the goodness and legacy of his great work.  This project itself would not be possible without his pathfinding and generous sharing of the knowledge.

### Screenshots & Videos

The dashboard is where most of your key information and controls are at.  This is the screen that greets you when you access the PiFire WebUI on your PC, Mac or Tablet in a browser.

![Dashboard](https://github.com/nebhead/PiFire/blob/main/docs/webui/PiFire-Dashboard-00.png)

For those of us who like to see the data, PiFire allows you to graph and save your cook history.  It's also a great way to monitor your cook in realtime.  

![History](https://github.com/nebhead/PiFire/blob/main/docs/webui/PiFire-History-00.png)

This is what PiFire looks like on your mobile device.

![Mobile Dashboard](https://github.com/nebhead/PiFire/blob/main/docs/webui/PiFire-Mobile-00.jpg)

![Mobile History](https://github.com/nebhead/PiFire/blob/main/docs/webui/PiFire-Mobile-01.jpg)

Here's a brief YouTube video giving a basic overview of the PiFire web interfaces.

##### PiFire Demo Video

[![YouTube Demo](http://img.youtube.com/vi/ni4YX5BMBWQ/0.jpg)](http://www.youtube.com/watch?v=ni4YX5BMBWQ)

A shot of the splash screen on the display when booting up.  

![Splash](https://github.com/nebhead/PiFire/blob/main/docs/photos/HW-Splash.jpg)

Typical temperature display for the grill.

![Display Temp](https://github.com/nebhead/PiFire/blob/main/docs/photos/HW-Display-Temp.jpg)

