ICP 2 - part 1, 2, bonus

### ICP 2 - Heartbeat monitor
[Video Link](https://youtu.be/M0gufBNDQhQ)  
Part 1
[Source Code](https://github.com/Gnkhakimova/CS5590-IoT/blob/master/ICPs/ICP-2/ICP2/ICP2.ino)  
Part 2 
[Source Code](https://github.com/Gnkhakimova/CS5590-IoT/blob/master/ICPs/ICP-2/ICP2/ICP2.ino)  
Bonus
[Source Code](https://github.com/Gnkhakimova/CS5590-IoT/blob/master/ICPs/ICP-2/ICP2/ICP2.ino)  
### Guidelines
### ICP Part 1
* Create a heartbeat module
* Which can display heartbeats on LCD
* Change the delay between heartbeats and compare the results. 
### ICP / ICE Part 2:
* Connect Wifi Module•Which is able to transmit the data to cloud
* Using ThingSpeak API key, try to fetch the sensor data
* Using ThingSpeak visualize the data
### ThingSpeak Set up:
ThingSpeakprovides very good tool forIoT based projects. 
By using ThingSpeaksite, we can monitor our data and control our system over the Internet, using the Channels and webpages provided  by  ThingSpeak.  ThingSpeak‘Collects’the  data  from  the  sensors,‘Analyze  and visualize’the data and‘Acts’by triggering a reaction. 
* Create accountCreate new channel
* Name the field
* Copy the API key and use it in your code
### Using Android App
You'll be able to visualizedata in any browser. But you might also check it on you Android based smart phone and visualize it whenever you want.
* Download and install ThingsViewapp from Google Play store on your Android device
* On the app, insert your channel ID number and click add. You'll find the ID on your ThingSpeak channel configuration
* The current values of each variable will be displayed in a graph
### ICP / ICE Part 3:
* Integrate project 1 with the current.
* If the heartbeat goes above 170 red led should blink
* If it drops below 100 green light should blink
* Put three push buttons for reset, turn off and turn on the LCD.
### ICP / ICE Bonus Points:
When there is no finger on the pulse sensor the reading should be reset to zero. For example if the BPM drops below 50 or boosts above 300 the BPM rate should be reset to zero or you can make your own scenario according to your feasibility. 
### ICP Guidelines (In Class Students):
1. ICP Submission is in pairs of two students.
2. Once completed, must be presented to TA or Instructor before the completion of the class.
3. Submission after class is considered as late submission. (Check the late submission policy in the syllabus)4.Record a video of your working project with brief explanation.
4. ICP Code with brief explanation and recorded video should be pushed to GitHub for evaluation of the grade.   

### ICP 2 Completion  
## Introduction  
Heartbeat monitor is used when someone is sick, increasing age, down feelings and if unusual things happening in body. 
## Objectives
The purpose of this ICP was to create heartbeat monitor which will display heartbeat on LCD, transfer data to the cloud and depending on heartbeat rate LEDs will blink. 
## Approaches/Methods
###  Part 1  
Design circuit to display heartbeat monitor on LCD device. Uploaded code to Arduiono and was able to see BMP change.
###  Part 2  
Connected to the cloud ThinkSpeak and uploaded data to cloud which gets displayed in chart also information is displayed on Android phone.   
###  Part 3  
Added LED lights to change color by rate. If above 100 RED ON, if below 80 BLUE ON, if between 100 and 80 GREEN ON.   
###  Bonus   
Partially completed buttons for turning off, on and resetting LCD. 
## Workflow  
* Design circuit
* Upload code  
* Display heartbeat rate on LCD  
* Transfer data to cloud
* Display chart on Android device
* Make LEDs blink depending on rate  
* Connect buttons to turn on, off and reset LCD.    
## Circuit diagram  
![](https://github.com/Gnkhakimova/CS5590-IoT/blob/master/ICPs/ICP-2/diagram.JPG?raw=true)  
## Parameters    
* Defined ThingSpeak cloud API  
* Defined Inputs and Outputs
* Defined output text for LCD  
* Defined logic for LED blinks  
* Defined input buttons logic for turning on, off and resetting LCD.
## Evaluation & Discussion    
Discussed different approaches and methods which can be used to complete ICP.  
## Conclusion  
Successfully completed ICP however tasks were little bit challenging, had to learn a lot of new techniques and approaches.   