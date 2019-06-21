# What you'll need..

Here is the list of parts i used to build this robot.. I used Nvidia Jetson Nano and it worked really well.. If you have a different SBC (Single board computer), give it a try and share your experience.. For Raspberry pi 3B, The Rtabmap sometimes will not work but you can try Gmapping..

[Nvidia Jetson Nano](https://www.arrow.com/en/products/945-13450-0000-000/nvidia ) - 99$ with free shipping

For interfacing with hardware, I used one ESP8266 (ESP-12) and a ESP 01 because i was able to connect all the things i needed to ESP 12 but as wheels rotated faster, with more interrupts esp lost wifi connection to the router. So i used separate esp for reading encoders.Of course you don't need ESPs, You can simply connect everything to a arduino. At first i was just going to control robt with laptop so i went with ESP. After that i was too lazy to change it.. You can try witha arduino. Just make sure everything published and subscribed to correct topics.. I'll post the schematic for circuit i build so you can change accordingly.

[NodeMCU ESP8266](https://www.ebay.com/itm/NodeMCU-ESP8266-ESP-12E-V1-0-Wifi-CP2102-IoT-Lua-267-NEW/232451934506?hash=item361f37092a:g:cIsAAOSwnn9ZlZuc)
 or
[ESP-12F ESP8266](https://www.ebay.com/itm/ESP-12F-ESP8266-WiFi-Wireless-Microcontroller-Module-IDE-Adapter-Plate-Arduino/401791007270?hash=item5d8c9c3a26:m:m0sB_DpoVDNVTHQyDZ-QcOg) - 3$

