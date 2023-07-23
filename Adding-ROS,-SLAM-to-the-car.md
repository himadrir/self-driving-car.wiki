I've decided to move some part of the previous wiki to a new page in order to separate jetracer and this phase of the build. <br />

## Update 08/03/23: Its 2023!, building Teensy Node<br />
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


## Update 01/06/23: Adding VESC, Mapping and AMCL<br />

I made some good progress with running basic algorithm like WALL_FOLLOW. After running into many issues I decided to replace the teensy node with a VESC ESC. The VESC controls the servo and the brushless motor. It has a ROS package that can be easily interfaced. It also provides odometry which I plan to fuse with IMU data using the robot localization package. <br />

For localization to work odometry from fusing LiDAR poses and IMU was used. The map was generated using hector slam package. The map was given a few touch ups using "GIMP" editor. <br />


Wall follow video:<br />
[![WALL FOLLOW](https://github.com/himadrir/self-driving-car/assets/89988896/4faca926-89af-4064-8049-6dec5e271fa5)](//www.youtube.com/watch?v=cOH1a4okqhw)

Localization video:<br />
[![AMCL](https://github.com/himadrir/self-driving-car/assets/89988896/e328b4fa-7d3e-4ebb-bb9b-48684b5b06fe)](//www.youtube.com/watch?v=8LbbMOwFnlw)<br />

[![FOLLOW THE GAP](https://github.com/himadrir/self-driving-car/assets/89988896/69ce1e2e-c99a-4aae-8219-c4a20c8f161d)](//www.youtube.com/watch?v=AjzJz3spivQ) <br />

## Update 23/07/23: Adding safety node, battery meter<br />
* Using the [lecture series from here](https://f1tenth-coursekit.readthedocs.io/en/latest/lectures/ModuleA/lecture02.html) I implemented a automatic braking node, that constantly scans the range data and calculates TTC or time-to-collision. If the TTC goes below a threshold the car is forced into a e-stop
* After managing to kill 2 out of 4 LiPos that I have due to excessive running and not paying attention to the voltage I decided to build a battery meter that would connect to the Jetson via rosserial. The battery meter consist of an Arduino Every and 4 voltage dividers. Current sensor will be added after the basic implementation is completed.