
                                  #   CANKAYA UNIVERSITY
                               #    FACULTY OF ENGINEERING
                               # COMPUTER ENGINEERING DEPARTMENT


                    ## **Test Plan, Test Design Specifications and Test Cases**
                                  ## Version 1
                                  ## CENG 408
                         ### Innovative System Design and Development II

                         ## **Sensor Programming with Using Android Platform**


                                   **     ## ESRA YILMAZ**
                                        ### 201411070
                              **          ## AHMET KARA**
                                        ### 201611674

			**	## Advisor: Assist. Prof. Dr. Sibel TARIYAN ÖZYER**




# 1.	INTRODUCTION
1.1 Version Control

![](http://i67.tinypic.com/2ev9t7t.png)

 ##    1.2 Overview
The use case of Sensor programming with using Android platform system users namely participant which had been determined in SRS document will be tested.

  ##   1.3 Scope
This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan. 

  ##   1.4Terminology

![]( http://i63.tinypic.com/szzejb.png)


# 2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature, there will be a Test Design Specification added at the end of this document.

## 2.1 GUI (Graphical User Interface)
The graphical user interface components are used in the project. The GUI section consists of the Main Menu. Each part of the GUI also contains smaller parts. GUI section, buttons configuration on the project, Bluetooth connection etc. It includes testing the functions of the GUI components used.

## 2.2 Connectivity	(CNC)
The connectivity part consists of 2 parts: first part to check the Bluetooth activity of your Android device and the second part to check the connection between the Android device and the Arduino Bluetooth module.

# 3.	FEATURES NOT TO BE TESTED
Features that will not be tested in this project; the resistance of the device to water, dust will not be tested.
# 4.	ITEM PASS/FAIL CRITERIA
## 4.1 Exit Criteria
•	100% of the test cases are executed
•	99.9% of the test cases passed
•	All High and Medium Priority test cases passed

# 5.	REFERENCES
[1] 	Group11_SRS_V2.0, March 13, 2018

[2] 	Group11_SDD_V2.0, March 13, 2018


# 6.	TEST DESIGN SPECIFICATIONS
## 6.1  Graphical User Interface (GUI)

### 6.1.1 Sub features to be tested

### 6.1.1.1	Start Button (GUI.STRT_BTN)
The participant can select a "Start" button. The robot becomes controllable after the start button is pressed.

### 6.1.1.2	Button Configuration (GUI.CNFGRTN_BTN)
The participant can select a "Button Configuration" button. When the user presses this button, they can edit the inputs of the button to control the robot movements.

### 6.1.1.3	Move Forward Button (GUI.FRWRD_BTN)
The participant can select a "Move Forward" button. After pressing this key, the robot moves forward.

### 6.1.1.4	Move Back Button (GUI.BCK_BTN)
The participant can select a "Move Back" button. After pressing this key, the robot moves back.

### 6.1.1.5	Move Right Button (GUI.RGHT_BTN)
The participant can select a "Move Right" button. After pressing this key, the robot moves right.

### 6.1.1.6	Move Left Button (GUI.LFT_BTN)
The participant can select a "Move Left" button. After pressing this key, the robot moves left.

### 6.1.1.7	Bluetooth Button (GUI.BLTTH_BTN)
The participant can select a "Bluetooth" button. When the user presses this key, it checks whether the Bluetooth connection is open for the application.

### 6.1.1.8	Exit Button (GUI.EXT_BTN)
The participant can select an "Exit" button. After pressing this key, the application will be closed.

## 6.1.3 Test Cases
![](http://i67.tinypic.com/14261r4.png)


# 6.2  Connectivity(CNC)

## 6.1.4 Sub features to be tested

### 6.1.4.1	Download the Application (CNC.DWNLD.01)
The user must install the application on the Android device so that the Robot connection can be performed.

### 6.1.4.2	Enter the Application (CNC.ENTRAPP.02)
The user must run the application after installing the application.

### 6.1.4.3	Bluetooth Connection (CNC.BLTTHC.03)
In order for the application to be able to connect to the Robot, the user must enable Bluetooth connectivity on their Android device.
### 6.1.4.4	The connection between Android Device and Robot(CNC.AR.04)
If the connection between the Android device and the robot cannot be established, an error report will be displayed in the user interface. If a connection is established, robot movements can be controlled through this connection and application.

### 6.1.4.5	Button Configuration (CNC.CNFGRTN_BTN)
The participant can select a "Button Configuration" button. When the user presses this button, they can edit the inputs of the button to control the robot movements.
## 6.1.5 Test Cases
![](http://i68.tinypic.com/2exmvkl.png)

# 7.	Detailed Test Cases 

![](http://i66.tinypic.com/mszxph.png)

![](http://i63.tinypic.com/34p1ds8.png)

![](http://i63.tinypic.com/iy1ked.png)

![](http://i68.tinypic.com/2n8x9ah.png)

![](http://i65.tinypic.com/hspdea.png)

![](http://i66.tinypic.com/53mz5x.png)

![](http://i63.tinypic.com/2i724pz.png)

![](http://i63.tinypic.com/2dhi8ug.png)

![](http://i64.tinypic.com/15874uu.png)

![](http://i63.tinypic.com/2ykbcjp.png)