                          **#LITERATURE REVIEW FOR SENSOR PROGRAMMING # **

                                    ESRA YILMAZ && AHMET KARA

                             Department of Computer Engineering, Cankaya University
                                             Ankara
                              

                  # **1._Abstract_** # 
There is a growing literature on sensors used for robot technology on Android platforms. The Android platform is an open-source, Linux-based operating system purchased by Google from Android Inc.in 2005 for smartphones and mobile devices. Android devices have many hardware components, such as orientation sensors, proximity sensors. And it also consists of software components such as operating system and core applications.In this regard, smartphones are becoming more powerful.Since it contains a lot of hardware components depending on the demand, it has become useful for robot control The goal of our project is to control basic robotic movements with using sensors on Android application. In this article, we have reviewed the academic thesis and articles that have provided the Android operating system and the robot control through Bluetooth. We identified and searched 11 works that have appeared in conferences and journals. We mentioned the source addresses of theses that we have examined in the reference section. We also summarized the results of the thesis in the conclusion part.

                  # ** 2._Introduction_** # 
In our daily life, electronic devices play a very important role to make life easier. Today, sensor technology is used in many areas. These areas include factories, shopping malls, hospitals, airports, and so on. There are many kinds of sensors such as sound, vibration, transportation, electric current, magnetic, radio, distance, speed, thermal, temperature etc.These sensor types can create a much more specific use area for the Android platform for users. These areas of use can be especially convenient for patients with disabilities, or they can be programmed to facilitate everyday life. In addition, the safety of the sensors in terms of security is increasing day by day. Sensors capable of detecting explosives or weapons are of vital importance, especially in military areas, for measures against possible terrorist attacks by civilian and military personnel. On the other hand, as the usage area becomes more widespread as compared to the years when the sensor technology was first produced, it is sold at a reasonable price, which is cheap and easily accessible due to its cost, especially in China market. Thanks to sensor technology there is no limit to what can be done.The most common areas of use for these sensors are different device types like Android-based mobile phone, tablet computer, smart clock. Through these devices, we can send and receive data to the sensors. An example of this is to control a robot with an Android smartphone. Through this communication between the devices, we can easily implement our needs. We have more than one option to communicate between devices. We can use any button on mobile devices or say some words (voice commands) to other intelligent devices such as robots, watches, or some applications. The goal of our project is to control basic robotic movements with using sensors on Android application.

                  # **3._Robotic Sensors_** # 
The most common areas of use for robotic sensors are different device types like Android-based mobile phone, tablet computer, smart clock. Through these devices, we can send and receive data to the sensors. An example of this is to control a robot with an Android smartphone. Through this communication between the devices, we can easily implement our needs.The user can use any button on mobile devices or say some words to other intelligent devices such as robots, watches, or some applications.

                  # ** 3.1_How Robotic sensor is work?_** # 
Designed the robot [1] will be controlled by an Android application and connectivity between the robot and smartphone will be based on the Bluetooth technology. Android application can send data to the robot using Bluetooth module which connected to Arduino. Those data will send the data to micro-controller. When sending input from users to the microcontroller, the microcontroller will process the data. After that, the robot can move according to with this output. Android devices have many hardware components, such as orientation sensors, proximity sensors. Sharma at all.[2] new generation smartphones have proximity sensors and acceleration sensors also included Bluetooth module and are powered by different operating systems such as Android. In our research, we have seen that different applications have been made about the Bluetooth controlled robots. If we look at [3], this thesis was written about using Bluetooth technology in Android phones to control the direction of movement of the robot and additionally to adapt robot to move light objects with the aid of the added motor. Robot control is provided with Bluetooth on Android phones. 

                  # ** 3.2_Parts and Properties of Robotic Sensor Elements_** # 
The system [4], consists of four-part. These are such as:
    1)Bluetooth technology
    2)Smartphone with Android operating system,
    3)Microprocessor (Arduino Uno R3) 
    4) DC Motor.  
Arduino Uno R3 which used a microprocessor based on ATmega328P is the robot's brain.Bluetooth is the bridge between the robot and the smartphone. The phone provides remote control of the robot.The DC motor makes the system moving. DC motor driver L293D is used here [6]. This motor driver helps attached two DC motors each other. They also used the HC-06 Bluetooth module to provide connectivity and designed a tiny car as a robot. In addition to this, some theses have been used in extra parts.Loic Frund [7], he used the proximity sensor, the ground sensor while developing a robot.And also used, microphone, speaker, and GPS. Another thesis Muhammed Jabir.N.K at all.[8], they used a soft catch to remove light boxes and also this thesis [9] used the soft catch arm to remove light boxes. 

                  # **3.3_Programming Language_** # 
Now let's see what programming languages are used. Jan Nadvornik at all.[10] used Java, Eclipse for Android phone application. Another thesis [11], they used Integrated Development Environment (IDE) is used for Arduino Uno's comments and messages.Also, they used Java Development Kit(JDK) for Java application and Java language and used Eclipse for writing Java codes.

                  # **4._Usage Areas_** # 
 Saurabh Khoje [1] Robots can be programmed for many different types of calculation which is very important and useful machines for use in industries, fabrication, manufacturing defect, and health industries. Robots can make faster and more accurate calculations when compared to humans. Nowadays Robotic systems are becoming more and more developed because of people needs.

                  # ** 5._Conclusion _** # 
In conclusion, [1]designed this project for creating a robot which can be controlled with Bluetooth with Android device.For this application, life can be easier. We can add more features like Wi-Fi connectivity, robotic arms, camera and different types of sensors for this project. There is no limit to what can be done using any types of sensors such as, speed sensor, temperature sensor, PIR sensor, ultrasonic sensor, etc. Also, [5] such projects will be a source of inspiration for projects to facilitate the lives of people with disabilities.

                  # ** 6._References_** # 
[1]- Khoje, S., Urad, D., Shirke, M., Robotic Control Using an Android Application, International Journal of Computer Science and Information Technologies, vol 7, no 2, p.773 - 776

[2]-Sharma, A., Verma, R., Gupta, S., Android Phone Controlled Robot Using Bluetooth, International Journal of Electronic and Electrical Engineering. , vol 7, no 5, p.443 - 448

[3]-Sruthilaya, G., CONTROL OF BLUETOOTH ENABLED ROBOTS VIA ANDROID APK, International Journal of Advances in Engineering &Technology, Apr., 2016., vol 9, no 2, p.262 - 267

[4]-K.Pathak, M, Khan, J., Koul, A., Kalane, R., Varshney R., Robot Control Design Using Android Smartphone, JOURNAL OF BUSINESS MANAGEMENT AND ECONOMICS, vol 3, no 2, p.31 - 33

[5]-KC, K, CONTROLLING A ROBOT USING ANDROID INTERFACE AND VOICE, Bachelor's thesis Degree programme: Information Technology Specialisation: Android and Arduino Development.

[6]-Verma, S, Android App Controlled Bluetooth Robot, Internal Journal of Computer Applications, vol 152, no 9, p.35 - 40

[7]-Frund, L, Intergacing an Android-based phone-robot with Webots, p.1 - 42

[8]-.N.K, M, Fayas, M., Mohan, M., Sajeev, M. and C.N, S., Wireless Control of Pick and Place Robotic Arm Using an Android Application, International Journal of Advanced Research in Electrical, Electronics and Instrumentation Engineering, vol 4, no 4, p.2410 - 2416

[9]-Shuvo, M, Android- Based Remote Robot Control System, American Society for Engineering Education.

[10]-Nadvornik, J. and Smutny, P. (2014). Remote control robot using Android mobile device. Proceedings of the 2014 15th International Carpathian Control Conference (ICCC).

[11]- Chakraborty, D., Sharma, K., Roy, R., Singh, H. and Bezboruah, T. (2016). Android application based monitoring and controlling of movement of a remotely controlled robotic car mounted with various sensors via Bluetooth. 2016 International Conference on Advances in Electrical, Electronic and Systems Engineering (ICAEES).


