# PIXY PANAND TILIT
Pixy pt is a prototype of a security camera. It memorize colors, so we  track and follow objects in order to resemble a real camera. 
The system works with two servos, one pixy cam, a wood frame for the pixy and the servos, and a aluminium wire to trnasmit the motion/movement from the servos to the pixy.

We have created a proto with porexpan, and a sphere of plastic to protect the camera. 

We have memorized orange as the main color we're going to follow, tracking the (y) and (x) position of the block recognized by the pixy, and then we calculate the difference between the center potion (x) and (y) form the servo and the block. Translating this info to angles with the arduino, we sent directly that info to the pixy so we don't have to connect the pixy with the arduino and the computer.
## COMPONENTS
![COMPONENTS](https://i.pinimg.com/originals/0e/c2/9e/0ec29ec7409059036e1be043c4b991b5.png)
## FLOWDIAGRAM
![FLOWDIAGRAM](https://i.pinimg.com/originals/3b/ad/66/3bad6686ace2bb599dffd3e7370b4454.png)
## PROTOTYPE
![PROTOTYPE](https://i.pinimg.com/originals/82/07/25/820725bb829b4f04af4622840ad1f2b4.png)

## CONCLUSIONS

It has been a very interesting project to carry out.
At first we wanted to relate the servos and the pixy cam in a set with the arduino and a code to elaborate, but when searching and trying to relate it, the servos did not work together with the pixy the way we wanted, so looking for information and help forums.
We have found that the pixy cam can work together with the servos without the need for a joint code.
And putting it into practice the servos worked well and detected and followed the color as it should.
Thanks to Pixy people and the code they share.
### VIDEO
[OURPIXYVIDEO](https://youtu.be/d97tdIxTyxw)





