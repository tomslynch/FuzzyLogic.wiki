# Welcome to the FuzzyLogic wiki!

## Objective

The MICS 2017 robot contest will consist of a 3-hole miniature golf course. Before playing a hole, the robot
may “look” at (or even run upon) a scaled down (quarter-sized) map of the hole. The map will indicate the
recommended robot route from tee to hole via a red line. The recommended route will have at most two
turns. Immediately after looking at the map, a robot will play the corresponding hole by hitting a real golf
ball (white in color). A robot’s score for the hole is the number of hits to move the golf ball from tee to the
hole, plus any penalty strokes for illegal play (e.g., pushing the golf ball too far instead of hitting it). A
robot’s total score over all three holes will determine its place. 

[Midwest Instruction and Computing Symposium](http://www.micsymposium.org/)


## Approach 

### Hardware:
Our approach included the following parts:

|     PART      |  DESCRIPTION  |
| ------------- | ------------- |
| [Project Box enclosure](https://www.amazon.com/Hammond-1591ESBK-ABS-Project-Black/dp/B0002BSRIO/ref=sr_1_2?ie=UTF8&qid=1493574303&sr=8-2&keywords=project+box+enclosure)  | The enclosure was used to house all the wiring and the H-bridge |
| [Arduino UNO](https://www.amazon.com/Arduino-Uno-R3-Microcontroller-A000066/dp/B008GRTSV6/ref=sr_1_3?ie=UTF8&qid=1493574614&sr=8-3&keywords=arduino+uno)  | We used the Arduino UNO to control all motor controls and senors  |
|     [Motor Shield and Stepper](https://www.adafruit.com/product/1438?gclid=CjwKEAjwlpbIBRCx4eT8l9W26igSJAAuQ_HGQ_IIFmhVgKnkiS3sJvCnX0U1qhkWEI-kq3yTjzVqkxoC3O_w_wcB)     |  This motor shield controlled the stepper orientations      |
|  [Chassis](http://www.robotshop.com/en/mini-robotshop-rover-chassis-kit.html)        |    Tank Chassis was used control construct the robot     |
| [Color Sensor](https://www.adafruit.com/product/1334)| Sensor to track the mapping via color input|
| [Ultrasonic Sensor](https://www.amazon.com/gp/product/B00E0NXTJW/ref=oh_aui_detailpage_o09_s00?ie=UTF8&psc=1) | Sensors used to track the distance of a golf ball vs a wall |
| [H-Bridge](https://www.amazon.com/gp/product/B014KMHSW6/ref=oh_aui_detailpage_o09_s00?ie=UTF8&psc=1) | Controlled the drive motors for the robot|
| [Voltage Regulator ](https://www.amazon.com/gp/product/B00BYTEHQO/ref=oh_aui_detailpage_o09_s02?ie=UTF8&psc=1)| Maintain voltages across different aspects of the robot|
|[Motor Batteries](https://www.amazon.com/gp/product/B00S9Y2OBC/ref=oh_aui_detailpage_o09_s00?ie=UTF8&psc=1)| Batteries used to control the motors|
|[Arduino Power Source](https://www.amazon.com/mophie-powerstation-External-Universal-Smartphones/dp/B01JB2459Y/ref=sr_1_4?s=electronics&ie=UTF8&qid=1493588999&sr=1-4&keywords=mophie+powerstation) | External power source to power the Arduino |



The final design of our robot included a custom Arduino configuration with tracks for movement, dual range sensors for ball detection, color sensor for pathfinding, and an advanced hitting platform. From the center the robot's housing is the arm extension to provide extra room for our hitter. The hitter is connected to a horizontal disk allowing the arm to rotate around the ball (+/- 90 degrees) in the direction we wish to hit. Another servo is connected to the hitter for the actual swing.


### Software:

The brains of the robot contains multiple modes depending on what part of the competition it is placed. In Pathfinder mode the robot continues along the red line as long as the sensor reads red along it's color sensor. At the initial state the robot will rotate until finding the red line. Once found, it records the shortest rotation to reach the line and continues to move in scaled units based on calibrating the robot. These scaled units come from the approximate distance the robot will reach if given x milliseconds of power to move forward. Once centered and the robot sees a color that isn't red, it will start rotating to find the the next straight path. After finally reaching the end by not detecting any new lines (>= ~180 degree rotation) it stores every rotation and distance travelled along the red lines.


The second mode is the Play mode in which we will actually begin to start hitting the ball towards the recorded end. Our method included hitting the ball, traveling 25% of the next recorded line, rotating to find the ball, and creating a tether from the recorded path to where the ball has ended up. Once the robot reaches the ball it positions itself to hit the ball and does so by calculating the triangle formed by (1) the position on the recorded line the robot left, (2) the current position of the robot, and (3) the end of the current line we were traveling on. With the distance calculated, the robot hits the ball to reach the end of the current line. This can be done simply with the recording rotation when creating the tether to the recorded path and the remaining distance of the recorded line.

This was looped until we stopped the robot for hitting the ball into the hole or if the robot's strikes surpassed a set failsafe limit. This failsafe was to provide a way of recovering in unforeseen or untested scenarios including the ball being against a wall, or corner, or a possible logic issue we missed. The failsafe would find the ball and would aggressively hit it in hopes of getting a better result than the previous tethered approach.



Our design process included many other ideas including ball detection with OpenCV, alternative ways of hitting the ball, and neural net mapping using simulation.



***

[Click Here For Photos](https://drive.google.com/drive/folders/0B0pM-QvXeDafYmh6a3VDd2hxR00?usp=sharing)

### Improvements:
- AHRS and IMU (with Kalman filters) for better movement records
- (x,y) grid of course with wall placements (OpenCV)
- Detecting and solving cases in which the ball is hugging the wall or in a corner
- Touchscreen implementation to change between modes (i.e reading map vs playing course) 


