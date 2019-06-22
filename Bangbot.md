My first impressions of the self-balancing robot from BangGood is mixed.  It looks like a quality built machine.  But the instructions are in Chinese and so far haven't been able to do much more than start it up and let it balance.  

The Bluetooth module does pair with my Windows 10 PC but the Microsoft Universal Bluetooth Pad App doesn't seem to do anything.  The module first shows up on the pc as an unknown device.  Then after pairing it's name is BT04-A.  I've ordered a HC-06 Bluetooth module to see if that makes a difference.    

No luck getting my iPhone to recognize the Bluetooth module.  After some research it seams that the HC-05 modules are not compatible with iOS.  Guess I need to find my old Android phone.  I'll order some HM-10 modules too which should pair with my iPhone.  

I have some pictures at http://www.shadeshelterstoolbox.com/shade_shelters_toolbox/bangbot/

An Arduino Uno can be swapped in for the Minibalance duino that came with the robot.  I was hoping there'd be a Github repository for this robot but haven't found it yet. There is a forum in Chinese.

The Minibalance duino has a Mega 328 P chip.
I'll list out which pins go to the modules soon.
![Minibalance duino and Arduino Uno](http://www.shadeshelterstoolbox.com/shade_shelters_toolbox/bangbot/IMG_1743.JPG)

The IMU is a GY-521 with a [MPU-6050](https://playground.arduino.cc/Main/MPU-6050/) chip.
One of the libraries in the Arduino IDE Library Manager is documented [GitHub](https://github.com/ElectronicCats/mpu6050).

![GY-521](http://www.shadeshelterstoolbox.com/shade_shelters_toolbox/bangbot/GY-521.JPG)

The wheels are 2-5/8" diameter.
The CG of the robot is approximately 2-1/2" above the ground.
I'll get an accurate weight asap.

![Minibalance duino and Arduino Uno](http://www.shadeshelterstoolbox.com/shade_shelters_toolbox/bangbot/IMG_1725.JPG)

![Minibalance duino and Arduino Uno](http://www.shadeshelterstoolbox.com/shade_shelters_toolbox/bangbot/IMG_1730.JPG)

![Minibalance duino and Arduino Uno](http://www.shadeshelterstoolbox.com/shade_shelters_toolbox/bangbot/IMG_1727.JPG)