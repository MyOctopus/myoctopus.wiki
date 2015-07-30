  
  
##My Octopus 

  

Is it a Smart Home? Is it a Cloud? Is it a Super Computer? It’s more than that!  

My Octopus is an open Smart Home Platform that will not only allow your house to be intelligent but also 
will provide a application platform hosted right in your home, in your light switches and sensors. Potential applications and uses are only limited by the imagination of the community of software developers – not 
really a limitation is it?  
 
Each “octopus” is a self-sustained node of your private cloud that adds “smartness” to your home. It can be built slowly with very low upfront cost, and can be configured in a matter of minutes with a very little DIY work through your smart phone. You can use it to control your lights, heating, house-ware, door locks and essentially any electronic device that can be switched on and off, controlled electronically or through software in any way.  

My Octopus can become what you want it to be, from a simple mobile controlled dimmer to a full AI-driven intelligent home that will make sure that you always have warm water when you need it and will switch off all the lights when you leave for holidays. It can also be your security system that will inform you whenever there is suspicious activity while you’re away.  

On the other hand it can also become your computing platform 
that can use spare CPU time to search for alien radio signals, host your website, speed up video encoding, 
mine crypto currency or become your NAS server that will keep your files nicely replicated across your home 
infrastructure, so even in case of multiple hardware failures they will stay available. All of this is accomplished 
thanks to unique architecture of the system that has never been applied in a smart home solution.
MyOctopus
Smart
Home
platfo
r
m
Build your smart home with one simple “Octopus” block
###Home-owners — End Users
You might ask, *“Why should I choose My Octopus over other solutions?”*  
well, here are few reasons: 
If you buy an other brand smart switch it’ll probably be a switch till' the end of its days, it might be smart, but it is nonetheless a switch. If you use a MyOctopus switch, you can make it into so much more 
(see Applications below).  


MyOctopus can be used as non-touch switch. It creates 3D field around it so it can recognize gestures 
even if you wear gloves!  Adding new functions to your system is as easy as installing apps from the app store.  

Installation is as simple as replacing the old switch with a new one, no need to buy a base station, no 
need to run new cables, no need for any significant upfront investment, design or any other major 
decision. Just pick the application you want to run, get the hardware and run it.  

Configuration takes only few minutes. Once the switch is powered  all you need to do is detect it through 
the mobile app, and give it a nice name (requires bluetooth). It will immediately connect to your existing 
network through your home current wifi infrastructure.  
  
If you don’t want to invest a lot, you can 
start with one switch only. There are still a
multitude of things you can do with it.
You can add as many devices as you want 
(given your wifi can handle that), and the 
more you add the higher the “IQ”  of your 
house will be.  

Not sure where to start? Here are a few sample applications:
AdaptiveDimmer
Control intensity of your lamp with mobile interface. Light will readjust itself in case 
of external light sources to keep constant lux-level.
LightSchedule
Scheduled light.
IFTTIntegration
Configure “If This Than That” actions with data and actions on your MyOctopus.
CareAfterMe
Application to support people with dementia, can be used to send messages to carers 
in case of lack of movement detection or if someone leaves home during sleep hours.
It can also remind of scheduled medicines.
MotivateMe
Application that would encourage you to exercise, might also be programmed to build 
up your self.
SmartAlarm
Switch installed in the bedroom can monitor your sleep quality and wake you up 
analysing your sleep cycle.
RemoteSwitch
Operates designated switches to on/off state when you’re detected to be away from 
home.
SmartThermostat
Controls your heating.
SmartImmersion
Controls water immersion system.
CryptoMiner
Mines Crypto currency coins when spare CPU is available.
SETI
Search for aliens when spare CPU is available.
NAS
Fully replicated distributed across entire infrastructure network share.
Developers/Technical Notes
Hardware:
Each device in the system is a fully fledged Linux platform running on an Intel Edison platform. But, given 
the open nature of the project. we do not plan to prevent developers from running the node software 
on any other hardware that is capable of such – and I’d guess anything with Python support will be 
able to run it.  
  

Within each MyOctopus devicem the following components will be available:
–
On/Off switch
–
Dimmer switch (for light and servo control)
–
4 IR Surface temperature sensors
–
4 Light Sensors
–
Ambient temperature sensors
–
Humidity Sensors
–
Barometer
–
Accelerometer
–
Air Quality sensor (including Smoke and CO sensor)
–
2 Microphones (L/R)
–
Directional Motion Detection (based on data from Light and IR Sensors)  
  

In addition to the above, add-on extensions will be available that can be attached to the switch through an 
expansion port – such as a temperature sensor tape for immersion tanks (adhesive tape that is 
attached to the tank) or temperature/humidity/barometer/light sensors that can be put outside to 
measuring external weather conditions.  

Software:
Applications can be developed in a language of your choice – initially we will support Python and JavaScript, 
but I can see no reason why we wouldn’t want to add support for Java, .NET, PHP or any other – whatever you can get to run on Edison.  
  
A few main points on the implementation below:  

Each device in the system will become a Node in the grid once configured with the current infrastructure 
during the set-up.
Nodes will organize themselves into \ DHT (Distributed Hash Table) that will provide the underlying 
foundation for the Key/Value Data Store, as well as an Execution Platform.
API will be very similar to Linda Tuple Space guidelines as per David Gelertner, providing easy to use 
interfaces for storage and execution.
All sensor data, events as well as application code, will be stored and accessed through the Key/Value 
stored through the API.
Processes will neither know or care which node do they run on and all communication will be done 
through the API.  
  

High level platform overview:  

Team:  

Larry
 — Created his first cloud computing platform as MSc dissertation project. Since then he works on parallel trade processing systems that can run through millions of trades in the blink of an eye. At night he turns 
into additive manufacturing superhero providing 3D printing consultations and helping all makers by running 
www.filamentshop.ie.  

Sylwi
 — Our electronics guru. His thoughts are more like electron beams that turn into complex circuits as 
he use his lightsabre-iron and force forged solder in the low voltage lands.  

Petr
 — With The calmness of a Tibetan monk he puts together lines of JavaScript code that connect users 
with the digital world of the web. As his alter ego he designs data warehouses proving that there is no Big Data big enough.  
  

Current project state:  

We’re working through it. We’ve created the first operational high amperage switch and bundled it with some 
sensors. We’re now testing and rotating various sensors, converting signals and trying to get most of what’s 
possible from Edison. In the meantime. the first cut of an UI work and back-end design is ongoing.  

  

