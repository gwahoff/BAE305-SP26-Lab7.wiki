# Labratory Report for Lab 7 of BAEm 305

## Lab 7 - There's an App for That: App Development

By: Gretchen Wahoff and Jasmyne Huynh


Date: 3/23/26


# Introduction

The goal of this lab is to learn how to use programing to create an interactive app that controls an already constructed circuit. For this lab our circuit was the SparkFun inventor kit car. In order to create a program that can be used as an app, we used App Inventor from MIT. This website allowed us to create our apps using block code, a simpler way of coding. We needed to create a series of buttons that controls the car movement and speed. After some trouble shooting, we were able to get our app created and functioning with controls for forwards, backwards, left, right, and speed. The car would stop if an object was sensed in front of it. 

# Methods/ Tests

For this lab, the following items were used:

* RedBoard
* Ultrasonic sensor
* Two Motors
* Motor Driver
* Battery Pack
* Arduino IDE on a computer
* MIT App Inventor
* Android Running MIT AI2 Companion app
* HC-05 Bluetooth UART Module

## Part 1 - Assemble and test your robot

For part one we finished constructing our robot by adding the wheels to the motors and attaching them to the circuit board. Once it was built, we then tested our code from Lab 6 and made sure it worked properly. The tested code is as follows below.

```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//---------------------------------------------------------------------------
// INCLUDE THESE LINES AT THE BEGINNING OF THE SKETCH FILE
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int Speed = 0;           //stores the speed of the whole robot
boolean newData = false;
int botSpeed = 0;
//Code for part 1 of lab.



//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String speed ; // the speed input 
//Code for part 1 of lab.

const int trigPin = 7; // initilizes the trig pin
const int echoPin = 6;// initilized the echo pin
 

 
void setup() { // set up portion of the code. 
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
//set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);
  Serial.begin(9600);
   mySerial.begin(9600);       //Default Baud Rate for software serial communications

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed (23-200 from slow to fast) followed by a space ");
  Serial.println(" L = turn left, R = turn right, B = backward, F = forward, X= stop ");
  Serial.println("Example command: B 50 ");

}
 
void loop() {

  digitalWrite(trigPin, LOW); // trig pin/ set it to a low voltage to turn off the ultrasonic signal allowing for it to reset.
  delayMicroseconds(2); // delays the function of the circuit to let the sensor read/ function. 
  digitalWrite(trigPin, HIGH); // turn on 
  delayMicroseconds(10); // delays the function of the circuit to let the sensor read/ function.
  digitalWrite(trigPin, LOW); // turn off trig pin/ set it to a low voltage to turn off the ultrasonic signal allowing for it to reset.

  float duration, distance;

  duration = pulseIn(echoPin, HIGH); // starts the ultra sonic sound wave
  distance = (duration*.0343)/2; // speed of sound conversion
  mySerial.print("Distance: "); // distance measured in cm this line displays the distance in the serial monitor window
  mySerial.println(distance); // this prints the distance it is moving after Distance: in our serial monitor.
  Serial.print("Distance: "); // distance measured in cm this line displays the distance in the serial monitor window
  Serial.println(distance); // this prints the distance it is moving after Distance: in our serial monitor.
 delay(100);

  if ( true )
  {                                                    // the code always runs
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      speed = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      Speed = speed.toInt();

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);

    }
    recvWithEndMarker();  
                      // Calls a function to check the software serial port
  if (newData == true)                    // Any new data from the software serial port?
  {
    Serial.println("Test1");
    strcpy(tempChars, receivedChars);    // Creates a copy of the received data
    parseData();                         // Call to a function that parses the received Data
    botDirection = botDir;               // Assigns the direction received via softweare serial port
    Speed = botSpeed;               // Assigns the speed received via softweare serial port
    newData = false;                     // Reset the new data flag
    Serial.println(botDirection);        // Print new direction and speed
    Serial.println(Speed);
  }
      if (botDirection == "R")                         //if the entered speed is high
      {
        rightMotor(Speed);                                //drive the right wheel forward
        leftMotor(Speed);                                 //drive the left wheel forward
                                     
      }
       if (botDirection == "L")                         //if the entered speed is medium
      {
        rightMotor(-Speed);                                //drive the right wheel forwar                                //drive the right wheel forward
        leftMotor(-Speed);                                 //drive the left wheel forward
                                     
      }
       if (botDirection == "B")                         //if the entered direction is low
      {
        rightMotor(Speed);                                //drive the right wheel forward
        leftMotor(-Speed);                                 //drive the left wheel forward
                                     
      }
      if (botDirection == "F")
      {
        rightMotor(-Speed);                                //drive the right wheel forward
        leftMotor(Speed);                                 //drive the left wheel forward
                                     
      }
      if (botDirection == "X")
      {
        rightMotor(0);                                //drive the right wheel forward
        leftMotor(0);                                 //drive the left wheel forward
                                     
      }
  
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
  if (distance < 10.00)
  {
    rightMotor(0);
    leftMotor(0);
  }
}

  

/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

void recvWithEndMarker() {

    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
        Serial.println(rc);
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}

void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    botSpeed = atoi(strtokIndx);     // Use this line for sending speed as an integer
   Serial.println(botDir);
   Serial.println(botSpeed);

}
```
Once it was verified that the code worked accordingly, we then attached the battery pack to the robot in a place where it was less likely to drag on the table. 

## Part 2 - Develop the App

For this part of the lab, we used the App Inventor website created by MIT to develop our app and its functions. In the designer environment, we added 6 buttons to control the direction of the robot, and a sliderto control the speed. This allows the user to treat the robot like a remote control car controling it at various speeds. 

Once our buttons were created, we added in serial conncetion and a clock component. These allowed for there to be a connection between the phone, arduino, and the program. Finally, we created block code corresponding to Figure 1. in the lab document and used an android phone connected via the Arduino cable to test if our app worked correctly. 

## Part 3- Wireless Remote

The last step in this lab was creating a wireless remote to control our robot. For this, we added the HC-05 module to our circuit following Figure 2. in our lab document. Once this was wired, it allowed us to have bluetooth connection to our robot, creating opportunity for more range of motion. 

For the bluetooth connection to work correctly, we needed to add in a few lines of code, which was given to us shown in Figures 3 and 4 of our lab document, but copied from the "Lab- Template repository" from our instructor's GitHub account. Once the code was implemented and our original code was modified to fit it, we updated the app we just tested to work with a bluetooth connection by adding a BluetoothClient object and the ListPicker object to the block code. The BluetoothClient object allows the user to pair their device with the transmitter. 

Finally, we tested our code and showed it to our instructor. 


# Results

For Part 2 of the lab there needed to be an app designed to control the robot. The app would act like a remote control, so there was a button for each direction: left, right, forward, and backward. The app also included a slider to control speed and an additional button for stopping the car. Before the remote controls can be used, the user needed to initialize connection from the robot to the phone, hence the initialize set up button. It can be seen in image 2, in order to get the app to properly work with the code for our robot that it needed a letter input for direction and a speed value. To complete this the blocks required joining inputs of a letter and gathering the speed from the thumb position on the slider. The following images show what the app displayed on a mobile screen and the blocks used to design the app.

<img width="346" height="591" alt="image" src="https://github.com/user-attachments/assets/01249223-e066-4d64-985a-088fbc306d16" />

*Image 1: Display screen for app created in Part 2: Develop the App.*

![image](https://github.com/user-attachments/assets/51277af6-f58d-4c05-83b7-1b44f4ada82b)

*Image 2: Blocks used to create app for Part 2: Develop the App.*


For Part 3 of the lab there was a similar goal of developing an app to control the robot car. Differently for Part 2, this app needed to connect via Bluetooth. An HC-05 was integrated into the circuit to allow the Bluetooth connection. This app had a the same functions as the app from Part 2. The only difference being the app had to search for the HC-05 when initializing setup. The functions of the buttons and slider worked just as in Part 2. However, due to limited time, the app was not able to work with complete functionality. The following images show what the app displayed on a mobile screen and the blocks used to design the app. 

![image](https://github.com/user-attachments/assets/fc3cf82c-6a5b-40e0-b870-2f7bd4afeca5)

*Image 3: Display screen for app created in Part 3: Wireless Remote.*

![image](https://github.com/user-attachments/assets/a8d746dd-de02-4513-81b1-82dc03c2a5e3)

*Image 4: Blocks used to create app for Part 3: Wireless Remote.*

# Discussion

Discussion Question 1: what is the minimum speed that will move the complete car?
The minimum speed the car would move was 114. 

Unlike previous labs where we found the minimum speed to move the motor, 23, to move the assembled car, it required a speed of 114. Knowing this, the minimum value that the slider could go to was 114 and the max staying 255. 

From this lab we learned how to initialize variables in MIT App Inventor. We also learned how to how to set up commands to act when a certain button is being pressed. This knowledge can be transferred to future projects that might require a display screen with user interaction. From Part 3 we also learned how to integrate a Bluetooth function into the robot and make it communicate with our app. We also learned between Parts 2 and 3 that there is a different process in initializing the set up when it comes to wired versus wireless. Lastly, we learned towards the end of the lab how to Save As on MIT App Inventor, which can save time when there only needs to be a few minor changes to an original file, but wanting separate files. Originally our group could not find the Save As function, so time was wasted recreating the original file.

# Conclusion
This lab showed us how to integrate code and a working circuit to make a functioning product. We were introduce to block code and app development. It is important to learn about user interfaces and what buttons a user might need when developing an app. 

In the beginning of the lab, things worked smoothly when connecting our robot to the phone with the Arduino cable. When we attempted to connect the robot to the phone with the bluetooth connector, we ran into issues. It was believed the issues stemmed from our original code not matching the variables used in the instructors code we included. This created a lot of bugs and made it hard for our lab to be fully carried out in the end. In the future when this lab is recreated, it would be important to pay attention to the variables and the initilized names in each groups code to match it to the code the instructor provides. 

