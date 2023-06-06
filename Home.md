``Welcome to the self-driving-car wiki!

**MOTIVATION FOR THIS PROJECT:**
Being a hardcore F1 fan, cars intrigue me a lot. I came across JetRacer and F1Tenth competitions after some hours of digging looking for some car related project, which are basically autonomous car racing using various sensors like LiDAR, stereo camera, etc.

https://f1tenth.org/ <br />
https://github.com/NVIDIA-AI-IOT/jetracer <br />

**WHAT'S UP SO FAR?**
However the thing that held me back from building one asap was BUDGET. All of the list of parts, for both the type of cars run above 500$(about a 1000$+ from F1Tenth model and 650$ for JetRacer). However the project was too interesting to pass, something had to be done!
The parts that costed the most was the car itself 450$-600$ for the recommended car(F1Tenth recommended setup). The Jetracer platform seemed too small to tinker around with later. A bit more digging let me to this awesome thing!<br />

[3D Printed Car!!!](https://cults3d.com/en/3d-model/game/r-c-buggy-v1)<br />

 I had a printer so just had to pay 3$ for the files and 100hrs of printing here's the beast!<br />
![IMG_1128](https://user-images.githubusercontent.com/89988896/175996344-a976b5a1-3f38-463c-aad0-9fb198a8a6a1.jpg)

Total cost came out to be 100$ including filament, shocks, screws, nuts and some miscellaneous items.
I am using the Surpass Hobby 540 Brushed Motor+ESC combo from [here](https://rcprinter.com/products/540-motor-60a-esc-combo-kit).
I already had a Jetson Nano 4gb along with its camera, so I decided to try the [JetRacer setup](https://github.com/NVIDIA-AI-IOT/jetracer/blob/master/docs/tamiya/bill_of_materials.md), as it required almost the same parts(other than few extras, RC multiplexer switch, I2C PWM driver).<br />
In total the cost came around to be less than 200$. With the remaining electronics ordered I decided to take the car for a spin. I was pretty surprised the car held up well, I would say the worst damage was broken shafts, which luckily I had printed extras so no downtime for fun! 😄 

**UPDATE 27/06/2022:**<br />
The electronics came before the start of this weekend so I could get building, yaaay! Well I hadn't figured this but the electronics would need some mounting and the mounting plates suggested as part of the JetRacer build would fit my car! Well time to design some mounting plates on SolidWorks with no idea how to use Solidworks! 😆
Lots of YOUTUB-ING AND YOUTUB-ING we have something!<br />
Final CAD for the mounting board looks something like this:
![image](https://user-images.githubusercontent.com/89988896/176017091-65067bfd-5edb-4a1a-984f-bd9b858f4b2f.png)

<br />mounting board v1 with the Car, realizing a lot of mistakes were made
![IMG_1446](https://user-images.githubusercontent.com/89988896/176017174-512b8908-b19c-4df3-ba49-77d07e2b8531.jpg)
<br />
Revision of boards:
![IMG_1458](https://user-images.githubusercontent.com/89988896/176016548-19b4a47c-c38f-4a48-9bf2-231f03da7bb9.jpg)
<br /> After 4 iteration I got almost how I wanted the mount to be. If I had a bit more SolidWorks experience would have really sped up the process from 12hrs to maybe couple of hours, and also I really need to get a digital calipers and not use a standard scale to measure everything 🤣 

**UPDATE 29/06/2022:**<br />
<br />
![IMG_1455](https://user-images.githubusercontent.com/89988896/176365991-55cddabf-e3d7-4235-b5c5-426831faefc3.jpg)
So everything together looks good! I had few parts off a Sparkfun qwiic kit left which I used to rewire to get the I2C connection for the servo multiplexer that the Jetson will use to control the servo(for steering) and the motor(for throttle). For now I'll be using the JetRacer software for the Jetson to test the system. So the next tasks would be primarily:<br />
* Design mount for the IMX219-MIPI-camera 
* Get JetRacer example running

**UPDATE 10/07/2022:**<br />
It has been a while since I posted an update. A lot of things were done.<br />
![jetson cam mount](https://user-images.githubusercontent.com/89988896/178183559-1e716d5e-b0f6-4f70-b19f-9582179734cd.png)
<br />
The MIPI Camera mount for the car
<br />
<br />
Installing JetRacer was a breeze. It is pretty well documented [here](https://github.com/NVIDIA-AI-IOT/jetracer)
I ran the examples to test the hardware, which worked without any issue. Next was running the interactive regression notebook provided by JetRacer to train your JetRacer. The UI is like this:

![ui photo](https://user-images.githubusercontent.com/89988896/178184060-51fa2f54-8b4d-4ca5-bd97-d6b4964f3ad1.png)
I built the track using duct-tape and trained the model with 60 images. I had to repeat the training a lot of times to get the prediction correct for the steering. The track is too tight for the car as of now. I am planning to build a better track in the future to test it out even better.

<br /> So after couple of training runs this was the result obtained:
<br />You can checkout the video [here](https://youtu.be/hiAmVhaoj1Y)

<br />
<br />
<br />

**UPDATE 08/03/20223: Its 2023!**<br />
<br />
Its been a while since I have updated anything on the wiki, but I have been working behind the scenes to get the car working with ROS. So here's the progress. I am basically dividing the car working into two parts: **LOW-LEVEL** and **HIGH-LEVEL** stuff. The LOW_LEVEL stuff includes controlling the motor, servo(and few WS2812 LEDs which I plan to use for debugging/status LEDs)
<br />

Currently the LOW-LEVEL node is run on a Teensy 4.0 running Ardunio. You can find the code for the node [here](https://github.com/himadrir/self-driving-car/blob/main/Arduino%20control%20node/ackermann_node/ackermann_node_v2.ino)
The Teensy accepts /cmd_vel topic from the ROS-Stack which makes up the HIGH-LEVEL stuff(mentioned later). It uses linear x vel msgs to drive the motor and angualr z vel to drive the servo. In order to make sure the wheel moves at the given velocity a PID controller is implemented on the motor. The reported velocity and theta from servo(I am returning theta value from servo and not using angular z vel from the /cmd_vel topic as my servo is mechanically constrained and might not be able to go to a specified angle. Thus I am reporting back the theta value after the servo has moved) is used for raw odom from wheel calculation which is going to be fused with a IMU using the "robot_ekf_package" in ROS. Velocity is calculated by the Teensy using a LM393 based encoder.

<br />
<br />

**ROS** <br />

Currently I am running **ROS Noetic** on a **NVIDIA Jetson Nano 4GB** with some swap memory enabled to prevent it from crashing due to low-memory. The sensors used are as follows:<br />

1. [LD19 Lidar](https://www.dfrobot.com/product-2610.html) <br />

2. [Realsense D435i](https://www.intelrealsense.com/depth-camera-d435i)<br />

3. [WITMOTION IMU](https://www.amazon.com/High-Precision-Accelerometer-Magnetometer-Triple-Axis-Inclinometer/dp/B08HD8HWRW/ref=pd_lpo_2?pd_rd_w=QLl7y&content-id=amzn1.sym.116f529c-aa4d-4763-b2b6-4d614ec7dc00&pf_rd_p=116f529c-aa4d-4763-b2b6-4d614ec7dc00&pf_rd_r=R17E8CJXPXYQ9KNPHGN3&pd_rd_wg=iaDGR&pd_rd_r=ec36db96-d20e-495d-a8ea-dafa9c403b03&pd_rd_i=B08HD8HWRW&psc=) <br />


**UPDATE 01/06/20223**<br />

I made some good progress with running basic algorithm like WALL_FOLLOW. After running into many issues I decided to replace the teensy node with a VESC ESC. The VESC controls the servo and the brushless motor. It has a ROS package that can be easily interfaced. It also provides odometry which I plan to fuse with IMU data using the robot localization package. Wall Follow video [here](https://youtu.be/cOH1a4okqhw) <br />

For localisation to work odometry from fusing LiDAR poses and IMU was used. The map was generated using hector slam package. The map was given a few touch ups using "GIMP" editor. AMCL video [here](https://youtu.be/8LbbMOwFnlw) <br />






