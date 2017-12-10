
ÇANKAYA UNIVERSITY















Software Requirements Specification



             Sensor Programming with using Android Platform


                 Esra YILMAZ-201411070, Ahmet KARA-201611674

10/12/2017
 

Table of Contents


1.INTRODUCTION.........................................................................................................4

1.1 Purpose .......................................................................................................... 4 

1.2 Scope of Project.................................................................................................. 4 

1.3 Glossary ......................................................................................................... 6 

1.4 References ....................................................................................................... 6

1.5 Overview of the Document ......................................................................................... 6

2. OVERALL DESCRIPTION ............................................................................................... 8
 
2.1 Product Perspective .............................................................................................. 8

2.1.1. Development Methodology ....................................................................................... 8 

2.2 User Characteristic .............................................................................................. 10 

2.2.1. Participants .................................................................................................. 10

3. REQUIREMENTS SPECIFICATION ........................................................................................ 10 

3.1 External Interface Requirements .................................................................................. 10 

3.1.1. User interfaces ............................................................................................... 10 

               3.1.2. Hardware interfaces  ........................................................................... 10

               3.1.3. Software interfaces ............................................................................ 10

               3.1.4. Communications interfaces ...................................................................... 10

               3.2 Functional Requirements ........................................................................... 11
 
               3.2.1. Menu Use Case for User ......................................................................... 11

               3.3 Performance Requirement ........................................................................... 12 
               
               3.4 Software System attributes ........................................................................ 12 

               3.4.1. Portability .................................................................................... 12 

               3.4.2. Performance .................................................................................... 12 

               3.4.3. Usability ...................................................................................... 12 

               3.4.4. Adaptability ................................................................................... 13 

               3.4.5. Scalability .................................................................................... 13 

               3.5 Safety Requirement ................................................................................ 13
 
4. REFERENCES ........................................................................................................ 13

















  						 


List of Figures

Figure 1 All sprints on the board
Figure 2 Scrum Board with tasks


Figure 3  Menu Use Case for User
























































 

1.	INTRODUCTION


1.1 Purpose

The purpose of this document is describing the project which is called sensor programming with using the Android platform. Our goal in this project is to create robots that recognize the obstacles. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. Moreover, the SRS document explains how the user interacts with the project. 

1.2 Scope of Project

	In our daily lives, sensors used in conjunction with electronic devices play a vital role in facilitating life. Today, sensor technology is used in many areas. Examples of areas where sensor technology is used include military, airport, factory, shopping mall, and hospitals. Today, there are even taps that feel the movement of the hand using the sensor. There are many sensor types such as sound, vibration, transport, electric current, magnetic, radio, distance, speed, thermal, infrared, temperature. These types of sensors can create a much more specific use of the Android platform for users. These areas of use can be particularly suitable for people with disabilities, can guide them, and can alert them to obstacles to be met. It can be programmed to facilitate everyday life. In addition, the reliability of sensors is increasing day by day in terms of security. Sensors capable of detecting explosives or weapons have vital preventive measures to detect the location of terrorists, especially in military areas, to take countermeasures against possible terrorist attacks by civilian and military personnel. On the other hand, the sensor technology is being sold at a reasonable price as its use becomes more widespread over the years when it was first produced. This cost is cheap and easily accessible, especially in the Chinese market. There is no limit to what needs to be done with using sensor technology. These sensors are most commonly used devices, such as Android-based mobile phones, tablets, smart clocks. With these devices, we can send data to sensors and easily receive data. An example of this is to control a robot with an Android smartphone. With this communication between the devices, we can easily implement our needs. We have more than one option to communicate between devices. You can use any button on the mobile device, or you can say some words (voice commands) to other smart devices, such as a robot, clock, or some applications, or alert you to an obstacle when you see an obstacle. The purpose of our project is to control the basic movement of the robot using the Android application. The robot will be able to check whether there is a moving object using the obstacle recognition sensor and the temperature sensor. In addition, this robot can be used in military areas if robust and advanced materials are used. In short, this project is a prototype of a robot that can be used in a more advanced and military field. In this project, there is only one user as an actor. During this project, the user can control the robot using Android devices. The user will be able to use the Android device to control basic movements such as left, right, forward, and backward movement. 

1.3 Glossary



Term	Definition
User	The user who interacts with the application. Anyone with an Android phone can use this application.
	
	
Arduino Uno	The Arduino Uno is the robot’s brain [1]
	
DC Motor	The DC motor makes the system moving
	
	
HC-06 Bluetooth
Module	The HC-06 Bluetooth module to provide connectivity and designed a tiny car as a robot.
	
	
Android Devices	The Android devices provide remote control of the robot.
	
	
Ultrasonic Sensor

	Ultrasonic sensors are sensors that emit ultrasonic sound waves and can determine the distance between them by calculating the time it takes for them to strike the obstacles.
Motor Shield	The Motor Shield controls the speed and direction of the motor.
	






1.4 References 

[1] Verma, S, Android App Controlled the Bluetooth Robot, Internal Journal of Computer Applications, vol 152, no 9, p.35- 40

1.5 Overview of the Document

The second part of the document describes functionalities of the sensor programming with using the Android platform. Informal requirements are described and it is a context for technical requirement specification in the Requirement Specification chapter.

Requirement Specification chapter is written for software developers and details of the functionality of the application are described in technical terms. 

2.	OVERALL DESCRIPTION

2.1 Product Perspective

	Sensor programming using the Android platform is a system that allows the user to control the robot in real time with the Bluetooth module. Thanks to the exchange of data, the robot informs the user that the obstacle is due to the ultrasonic sensor and the infrared and thermal sensor. At this point, data exchange takes place between the user and the robot.

2.1.1. Development Methodology

	While developing the project, we planned to use the Scrum of the Agile software development methodology. A brief description of Scrum is the application development method in software engineering. The basic feature of this development method depends on the observer, the developer, and the repetition. The product owner is the person who gives the products quests, the scrum manager who manages the development team, and a development team is a group of developers working on the program according to the program. The development team has a daily meeting every morning which should be maximum 15 minutes. First, the development and problems of the project are kept on a daily basis and the development of the project is monitored by everyone. At the next stage, product functions are delivered to the customer at regular intervals and evaluated by the customer. And finally, product requirements are not determined at the same time, they are evaluated repeatedly, and adaptations and adjustments are made according to the situation. The aim is to produce the desired product quickly, cheaply and in good quality. Scrum’s period of time which could be 30 days on average. The actions requested by the user are developed and re-glanced over a period of two or four weeks called "Sprint" (figure 1). These sprints are based on the requirements of the user. At the end of each Sprint, the functional part of the software is gone and the customer is available for delivery(presented to the customer for validation). Scrum is a method for experiencing agile software development principles. For this reason, the scrum board consists of six phases. These are such as (figure 2):
 1) ("Project Needs") are all processes.
2) ("ToDo") priority.
3) ("During Progress") there are tasks created.
4) ("Review") is shown through the eyes.
5) ("To Deploy") contains the modules that are ready.
6) ("Done") indicates processes that are running successfully.
Members of the software team will give you a brief overview of what tasks you are working on in Scrum the day before and what your tasks are about to finish. Tasks that will not finish in a day are marked with a red dot. Thus, the obstacle to be encountered is easily detected and resumed from where it left off. The advantages of Scrum is included working with specialists in with small size group, playing an important role in communication, facilitating information sharing with day-to-day meetings, self-organization, and self-planning [1]. It also focuses on the consistency of stages and the duration of the order with software development process models to improve the intended software product within time and cost estimates [2].

 
     Figure 1. All sprints on the Scrum Board

 
    Figure 2. Scrum Board with task

 

2.2 User Characteristic

2.2.1. Participant

2.2.1.1. Participant must be anyone who can use  Android devices.


3.	REQUIREMENTS SPECIFICATION


3.1 External Interface Requirements

3.1.1. User interfaces

The user interface will be worked on Android platform.
3.1.2. Hardware interfaces

The project requires Android device. The Android device requires necessary drivers installed on the Android platform. Also, it requires Bluetooth connection. The robot requires two DC Motors, obstacle recognition sensor, a thermal sensor, Arduino Uno, Bluetooth module.

3.1.3. Software interfaces

There is only software interface for the Android phone application. In this application, there will be left, right, go, back buttons and their interfaces.
3.1.4. Communications interfaces

	As a communication interface, there is a Bluetooth module that exchanges data between the robot and the Android device. In addition, the obstacle detection sensor and the temperature sensor enable the determination of the obstacles to be encountered. 
3.2 Functional Requirements

3.2.1.  Menu Use Case for User

Use Case:

Left

Right
Go
Back
Exit

Diagram:

 
Figure 3. Menu Use Case for User



Brief Description:
Figure 3  shows menu use case for user diagram. When the user entered the application, the user can display the controls menu then the user can control the robot by using this application. A user can execute functions of move right, move left, go and back.

Initial Step-By-Step Description:

	
1.	The user can start an application without login. 

2.	If the user selects go button, the robot moves ahead.

3.	If the user selects back button, the robot moves back.

4.	If the user selects the left button, the robot moves left.

5.	If the user selects the right button, the robot moves right.




3.3 Performance Requirement
Minimum requirements for running application are:

1.	Device: Android Devices
2.	Operating system: Android (version 3.0 or higher)


3.4 Software System attributes


3.4.1. Portability

The application can design for Android platform.

3.4.2. Performance

There will be no problem in terms of performance because the application is a simple application.
The user should be as close as possible to the device because of Bluetooth is limited connection area.

3.4.3. Usability


When the Bluetooth connection fails, an error message, which explains the reason that why the Bluetooth lose connection should be displayed.



 




3.4.4. Adaptability

Since no data is acquired and saved from the runtime, there is no adaptability requirement.

3.4.5. Scalability

Since only one user uses the system at a time, there is no scalability requirement.

3.5 Safety Requirement

Bluetooth requires at most 10 meters square area. There may be an obstacle in the working environment. The robot recognizes these obstacles 10 cm in advance using the sensor. If the robots crash the obstacles, the robot may be damaged.
As a result of excessive use, the eyes of the user may be deteriorated and the user may be exposed to radiation.

4.	REFERENCES

[1] Ounsrimuang, P. and Nootyaskool, S. (2017). Introducing scrum process optimization. 2017 International Conference on Machine Learning and Cybernetics (ICMLC).

[2] Koc, G. and Aydos, M. (2017). Trustworthy scrum: Development of secure software with Scrum. 2017 International Conference on Computer Science and Engineering (UBMK).



























***
