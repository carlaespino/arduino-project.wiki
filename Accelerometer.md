We have tried reading the accelerometer with a smoothing code in order to avoid the noise or erratic reads of the sensor. Here you have the [link](https://www.arduino.cc/en/Tutorial/Smoothing) to the original code. Here you can see the adaptation of the code in order to make it work for our project with a 3 axis accelerometer.

```c

/*

  Smoothing

  Reads repeatedly from an analog input, calculating a running average
  and printing it to the computer. Keeps ten readings in an array and
  continually averages them.

  It reads the analog input from the 3 axis of the accelerometer and calculates 
  an average value in order to avoid the erratic readings of the accelerometer.

  The circuit:
      Analog sensor (3 axis accelerometer) attached to analog input 1, 2 and 3

  Created 22 April 2007
  By David A. Mellis  <dam@mellis.org>
  modified 9 Apr 2012
  by Tom Igoe
  http://www.arduino.cc/en/Tutorial/Smoothing
  modified 6 Dec 2016
  by Hans Lopez, Margalida Rius and Carla Espino
  This example code is in the public domain.


*/


// Define the number of samples to keep track of.  The higher the number,
// the more the readings will be smoothed, but the slower the output will
// respond to the input.  Using a constant rather than a normal variable lets
// use this value to determine the size of the readings array.
const int numReadings = 10;

int readingsx[numReadings];      // array where we save the readings from the analog input
int readingsy[numReadings];      
int readingsz[numReadings];    
int readIndex = 0;               // the index of the current reading
int totalx = 0;                  // the running total (x axis)
int averagex = 0;                // the average (x axis)
int totaly = 0;                  // the running total (y axis)
int averagey = 0;                // the average (y axis)
int totalz = 0;                  // the running total (z axis)
int averagez = 0;                // the average (z axis)

int acelx = A1;                  // we connect the x pin to A3 pin 
int acely = A2;                  // we connect the y pin to A2 pin 
int acelz = A3;                  // we connect the x pin to A1 pin 


void setup() {
  // initialize serial communication with computer
  Serial.begin(9600);
  // initialize all the readings to 0
  for (int thisReading = 0; thisReading < numReadings; thisReading++) {
    readingsx[thisReading] = 0;
    readingsy[thisReading] = 0;
    readingsz[thisReading] = 0;
  }
}

void loop() {
  // subtract the last reading to the total
  totalx = totalx - readingsx[readIndex];
  totaly = totaly - readingsy[readIndex];
  totalz = totalz - readingsz[readIndex];
  // read from the sensor (accelerometer)
  readingsx[readIndex] = analogRead(acelx);
  readingsy[readIndex] = analogRead(acely);
  readingsz[readIndex] = analogRead(acelz);
  // add the reading to the total
  totalx = totalx + readingsx[readIndex];
  totaly = totaly + readingsy[readIndex];
  totalz = totalz + readingsz[readIndex];
  // advance to the next position in the array:
  readIndex = readIndex + 1;

  // if we're at the end of the array...
  if (readIndex >= numReadings) {
    // ...wrap around to the beginning:
    readIndex = 0;
   // calculate the average 
  // (only when it gets to the end of the array)
      averagex = totalx / numReadings;
      averagey = totaly / numReadings;
      averagez = totalz / numReadings;
   // print the values
    Serial.print("X");
    Serial.print(averagex);
    Serial.print("Y");
    Serial.print(averagey);
    Serial.print("Z");
    Serial.print(averagez);

  }
  delay(10);        // delay in between reads for stability
}

``` 

In order to understand better the structure of this code we have drawn a diagram. By this diagram we can see how the code saves the analog input (or another sensor) to an array -which in this example has a capacity of 10 values from position 0 to 10- and when it gets to the last position calculates the average of all the values saved in the array. This helps us avoid the erratic readings of the sensors. We have found a very detailed explanation of the original code from the Arduino Site here in this [tutorial](https://programmingelectronics.com/tutorial-23-smoothing-data-old-version/).

![Average](https://github.com/carlaespino/arduino-project/blob/3130ebbb4a637079c2434ea0632fd1ae9040a0bf/roda.jpg)

###Connection Diagram

![Accelerometer Connection Diagram](https://github.com/carlaespino/arduino-project/blob/master/esquemas/accelerometer.png)

###Check movement code

By testing the code a few times attaching the accelerometer to a toothbrush we have decided to dismiss the z axis input and just use the x and y axis data to check its movement. Also we have added a function to check the movement by establishing a "static" value for each axis and comparing it to the average value of each axis every 100 milliseconds (when the array gets to the end). If the read value (already smoothed) is outside the established range we change the movement value to 1 (there is movement) if not we assign to the movement variable a value of 0 (the toothbrush is not moving).


```c
 if ((abs( averagex - xstaticval) > 5) || (abs(averagey - ystaticval) > 5)) {
        movement = 1;
      } else {
        movement = 0;
      }
```

###Save the static value

But there is a problem by checking the movement comparing the read values to a established value, it changes depending on the position of the accelerometer and if it is not well fixed it changes. So we assign a value to the staticval in the setup in order to not have to change it everytime we assemble the circuit.

```c
xstaticval = analogRead(acelx);
ystaticval = analogRead(acely);
```

###Check brushing movement 

In order to get a more reliable input of the toothbrush movement we have decided to make an average of the movement input. Now we want to check if there is brushing movement so we have made an array where we keep the movement values (40) and make an average every time the array ends (we get the average value every 400 milliseconds: we read the analog input every 10 millis and the array has 40 numbers). If we get a value higher than 0.5 (we have read more than 20 --> movement = 1) we can say there is brushing movement, we change the brushing variable value to 1. 

```c
int acelx = A3;  //the pin where we connect the analog read from the x axis of the accelerometer
int acely = A2;  //the pin where we connect the analog read from the y axis of the accelerometer
int xstaticval = 338;   //the value of the x axis when the toothbrush is still
int ystaticval = 338;   // the value of the y axis when the toothbrush is still

void setup(){
  for (int thisReading = 0; thisReading < numReadings; thisReading++) {
    readingsx[thisReading] = 0;
    readingsy[thisReading] = 0;
  }
  for (int thisReading = 0; thisReading < numReadingsMov; thisReading++) {
    readingsMov[thisReading] = 0;
  }
}
void loop(){
void ReadAccel() {
  if (millis () % 10 == 0) {
    // subtract the last reading:
    totalx = totalx - readingsx[readIndex];
    totaly = totaly - readingsy[readIndex];
    totalMov = totalMov - readingsMov[readIndexMov];
    // read from the    sensor:
    readingsx[readIndex] = analogRead(acelx);
    readingsy[readIndex] = analogRead(acely);
    readingsMov[readIndexMov] = movement;
    // add the reading to the total:
    totalx = totalx + readingsx[readIndex];
    totaly = totaly + readingsy[readIndex];
    totalMov = totalMov + readingsMov[readIndexMov];
    // advance to the next position in the array:
    readIndex = readIndex + 1;
    readIndexMov = readIndexMov + 1;

    // if we're at the end of the array...
    if (readIndex >= numReadings) {
      // ...wrap around to the beginning:
      readIndex = 0;
      /*Serial. print("y");
      Serial.println(averagey);
      Serial. print("x");
      Serial.println(averagex);*/
      averagex = totalx / numReadings;
      averagey = totaly / numReadings;
      if ((abs( averagex - xstaticval) > 5) || (abs(averagey - ystaticval) > 5)) {
        movement = 1;
      } else {
        movement = 0;
      }
    }

    if (readIndexMov >= numReadingsMov) {
      readIndexMov = 0;
      averageMov = totalMov / numReadingsMov;
      if (averageMov > 0.5) {
        lastbrushing = brushing;
        brushing = 1;
      } else {
        lastbrushing = brushing;
        brushing = 0;
      }
       Serial.print("B");
       Serial.println(brushing);
       Serial.print("LB");
       Serial.println(lastbrushing);
    }
  }

}
}

```
Here's a diagram that explains the readaccel() function.

![Readaccel() Diagram](https://github.com/carlaespino/arduino-project/blob/master/esquemas/averagetotal.png)


