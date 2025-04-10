 # Lab 9: Take Control: The PID Feedback Controller  

By Noah Gallegos, Kyler Kromer 

Submitted: 4/9/25 

## Introduction 

The main idea of this lab is to use a PID controller to keep the robot on wheels a certain distance from an object. A PID controller works by calculating an error between the desired value for the process (setpoint), and the measured value. After this, the error is fed into three blocks: an amplifier, an integrator, and a differentiator. The outputs are summed and applied to the process actuator. Each of these can increase or decrease the effect in the process. In our case, the process is the control of the robot. In our case, the ultrasonic sensor is the sensor, and the car motors are the actuators. In our case, we found the best values for the three constants, Kp, Ki, and Kd to be 10, 1.4, and 0.3 respectively. These values allowed for the smoothest motion of the robot to keep the specified distance from the object.  

## Materials 

-SparkFun Inventor’s kit

-RedBoard 

-ultrasonic sensor 

-two motors 

-motor driver 

-battery pack 

-computer to run the Arduino IDE.  

## Methods 

For this lab, we will be using the built motor that we used in previous labs (lab 6, lab 8 except for the Bluetooth option). Therefore, the robot should already be built. Below is a picture of the final product and how the robot should look prior to this lab.  

Part 1 – PID Use  

This section will involve making changes to the Arduino Sketch used back in lab 6 to implement the PID controller, the Arduino Sketch from lab 6 will be located at the bottom of the report below the conclusion, to allow for easy copying since the code is copied straight from a previous lab.  

The first step is to install a new library on Arduino IDE. To do this, open the library manager on Arduino IDE by going to Tools and then ManageLibraries and search for “PID_V2.” Install the latest library that is by Brett Beauregard.  

Citation for Library:  

Beauregard, B. (n.d.). PID_V2: A library for implementing PID control on Arduino. Retrieved April 9, 2025, from https://github.com/br3ttb/Arduino-PID-Library.  

After the library has been installed, open your Arduino Sketch from lab 6 and modify it following the next steps.  

At the top of the sketch, include the library by writing the following line of code: #include <PID_V2.h> 

Define the setpoint, measurement, output, Ki, Kp, and Kd variables as type double. You may also set values to these variables. The following code line is how to define these, and is done below the inclusion of the library: double setpoint = 10; 

Before the setup function, create the PID instance. The following line of code will show you how to create this instance, using the variables you declared in the step above: PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT); 

Note: The first three have ‘&’ before them because they are pointers.  

The next step is to initialize the PID in the setup function. This sets up the initial conditions for the control loop and sets the integral term to zero, and also ensures a smooth transition from manual to automatic control. The next two lines will show you how to do this: 

myPID.SetTunings(Kp, Ki, Kd);  

myPID.SetTunings(AUTOMATIC):  

Next step is to run the PID after the distance value is gathered. This code will be run in the loop function, since it needs to be checked during each iteration to keep the robot a certain distance away.  

myPID.Compute(); 

This line will compute the output of the PID according to the values that were set, and write the output to its pointer.  

After this, you must write the setpoint, measurement, and output values to the serial port. This will allow you to verify the operation and make sure the code is working correctly. This line of code must be included in the loop. The following line of code shows how to write a value to the serial port:  

Serialprint(setpoint);  

Make sure the code is working correctly, by making sure the serial print values make sense for the setpoint, measurement, and output values.  

 

Part 2 – Keep Your Distance 

This section will involve using the PID controller to control the robot’s movements, moving it forward or back based on a distance setpoint from an object.  

The first step of part two is to write a function to indicate the robot to move forward or back based on the desired distance input. The library that you installed earlier in Part 1 will return an output value from 0 to 255, but the motor will not move the robot at a speed of 0. Therefore, you must test different speeds to find the minimum speed that will cause the robot to move. Then, you will use a map function to change the range from 0 to 255 to your desired range. The following shows the code needed for the map function where newminValue is the minimum speed to run the robot and newmaxValue is the new fastest speed you want the motor to run at, and check is the variable output of the motor speed:  

 

check = map(variable, 0, 255, newminValue, newmaxValue);  

 

For the writing function of indicating the robot to move forward or backward, you can use an if-else statement to run the robot forward or backward based on the desired distance reading.  

The next step is to modify the Kp, Ki, and Kd values that you set. You want to set the values so that the robot moves in a smooth motion and does not violently jerk back and forth when it goes from forward to reverse based on the reading. You want the robot to come to a smooth stop and then go the opposite direction to reach the desired distance value. After you believe you have found values that allow for a smooth transition, show the instructor.  

 

 

 

 

 

 

 

 

 

 

 

 

## Test Results 

This lab did not accrue any data numerically, but overall, our code was successful in running the robot forward or backward based on keeping the robot a desired distance from an object. Below will be code snippets of the added code to the original Arduino Sketch from lab 6.  


![IMG_2958](https://github.com/user-attachments/assets/12ffa298-ceb8-4977-800b-b5f8d5142077)

Figure 1: Robot car sensing wall in front of it 

 

 

## Discussion 

## Conclusion 

This lab successfully implemented a PID (proportional-Integral-Derivative) controller to autonomously regulate a wheeled robot’s distance from an object using an ultrasonic sensor and motor actuators. By turning the PID constants (ours were Kp = 10, Ki = 1.4, Kd = 0.3), the robot achieved smooth motion control, minimizing oscillations and maintaining the setpoint distance effectively. 