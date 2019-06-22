# What you'll need..

Here is the list of parts i used to build this robot.. I used Nvidia Jetson Nano and it worked really well.. If you have a different SBC (Single board computer), give it a try and share your experience.. For Raspberry pi 3B, The Rtabmap sometimes will not work but you can try Gmapping..

[Nvidia Jetson Nano](https://www.arrow.com/en/products/945-13450-0000-000/nvidia ) - 99$ with free shipping

![](https://i.imgur.com/vzWMzdn.png)

Our robot needs to see the world, so we need a some thing like a camera ? In our case we need a more like a depth sensor. I think the cheapest depth sensor at the market we can get right now is Microsoft kinect v1. I got one for like 30$ used one from ebay and it worked well. Also now we have kinect v2 also with better resolution and more. Personally I didn't had the chance to try one my self. For this build, you can go with kinect v1.

![](https://n1.sdlcdn.com/imgs/g/9/8/x5-0be97.jpg)


For interfacing with hardware, I used one ESP8266 (ESP-12) and a ESP 01 because i was able to connect all the things i needed to ESP 12 but as wheels rotated faster, with more interrupts esp lost wifi connection to the router. So i used separate esp for reading encoders.Of course you don't need ESPs, You can simply connect everything to a arduino. At first i was just going to control robt with laptop so i went with ESP. After that i was too lazy to change it.. You can try witha arduino. Just make sure everything published and subscribed to correct topics.. I'll post the schematic for circuit i build so you can change accordingly.

[NodeMCU ESP8266](https://www.ebay.com/itm/NodeMCU-ESP8266-ESP-12E-V1-0-Wifi-CP2102-IoT-Lua-267-NEW/232451934506?hash=item361f37092a:g:cIsAAOSwnn9ZlZuc)
 or
[ESP-12F ESP8266](https://www.ebay.com/itm/ESP-12F-ESP8266-WiFi-Wireless-Microcontroller-Module-IDE-Adapter-Plate-Arduino/401791007270?hash=item5d8c9c3a26:m:m0sB_DpoVDNVTHQyDZ-QcOg) - 3$

![](https://cdn.instructables.com/FCM/OBVH/IMF3U1SX/FCMOBVHIMF3U1SX.LARGE.jpg)

or I had one of these with adapter plate

![](https://i.ebayimg.com/images/g/0dsAAOSwl9RaQKxB/s-l1600.jpg)

I had it like for years laying there and it finally found it's purpose.

And I used one ESP-01 to publish encoder readings because of the problem i mentioned earlier. They were connected to nano through WiFi with rosserial. Like i said, to do what both of these did in my project, you can simply use a one arduino uno. I'll try to upload a code for that too..


You'll need motors with quadrature encoders. It will be easy for you. I went with ones similar to with these. Try to get it with wheels, coupler so it will make things easy.

[Encoder Gear Motors](https://www.aliexpress.com/item/DC-6V-210RPM-Encoder-Gear-Motor-4mm-Shaft-Encoder-Motor-With-Mounting-Bracket-65mm-Wheel-Kit/32889027863.html?spm=a2g0o.productlist.0.0.34942c4cwuIzGu&algo_pvid=6ff848b0-5128-499b-aa45-c72e4638ce5f&algo_expid=6ff848b0-5128-499b-aa45-c72e4638ce5f-2&btsid=71864dab-d297-421a-a2de-51ecdbe2df85&ws_ab_test=searchweb0_0,searchweb201602_4,searchweb201603_53) - 20$

![](https://ae01.alicdn.com/kf/HTB1_GX.c7fb_uJkSnb4q6xCrXXaq/1-2-set-6V-DC-210RPM-Encoder-Gear-Motor-4mm-Shaft-Mayitr-Powerful-Motors-With-Coupling.jpg_640x640.jpg)

As for motor controller, I went with good old [L298N](https://www.ebay.com/itm/New-L298N-DC-Stepper-Motor-Driver-Module-Dual-H-Bridge-Control-Board-for-Arduino/191674305541?epid=21024969493&hash=item2ca0adcc05:g:Jb0AAOSwESNZ7v2s) - 2$

![](https://i.ebayimg.com/images/g/Jb0AAOSwESNZ7v2s/s-l1600.jpg)
  
For the chassis, one of my friends helped me with designing this chassis and I got it laser cut. I'll add the design so may be you can use it too or just go with any chassis that can fit these stuff. But it needs to be a [Differential Drive](https://groups.csail.mit.edu/drl/courses/cs54-2001s/diffdrive.html). Like the wheel configuration of turtlebot.

Initially my robot chassis looked like this.

![](https://i.imgur.com/xoYsaun.jpg)

![](https://i.imgur.com/qd6Unw0.jpg)

So Also I used a 3S lipo battery which is 11.1v So i needed a 5v regulator and 3.3v regulators to step down voltages.
I used a 7805 5v regulator and LD1117AV33 3v regulator.

![](https://protosupplies.com/wp-content/uploads/2017/11/7805-Basic-Circuit.jpg)
![](https://i.stack.imgur.com/XwP3l.png)

So It seems like everything we need. Also get a vero board, some wires and usually soldering stuff ready. Let's start building.. I hope you enjoy this..