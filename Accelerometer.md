
```
//reading acceleration

//Analog read pins
const int xPin = A1;
const int yPin = A2;
const int zPin = A3;

//The minimum and maximum values that came from
//the accelerometer while standing still
//You very well may need to change these
int minVal = 265;
int maxVal = 402;

//to hold the caculated values
double x;
double y;
double z;


void setup() {
  Serial.begin(9600);
}

void loop() {

  //read the analog values from the accelerometer
  int xRead = analogRead(xPin);
  int yRead = analogRead(yPin);
  int zRead = analogRead(zPin);

  //convert read values to degrees -90 to 90 - Needed for atan2
  int xAng = map(xRead, minVal, maxVal, -90, 90);
  int yAng = map(yRead, minVal, maxVal, -90, 90);
  int zAng = map(zRead, minVal, maxVal, -90, 90);

  //Caculate 360deg values like so: atan2(-yAng, -zAng)
  //atan2 outputs the value of -π to π (radians)
  //We are then converting the radians to degrees
  x = RAD_TO_DEG * (atan2(-yAng, -zAng) + PI);
  y = RAD_TO_DEG * (atan2(-xAng, -zAng) + PI);
  z = RAD_TO_DEG * (atan2(-yAng, -xAng) + PI);

  //Output the caculations
  Serial.print("x: ");
  Serial.print(x);
  Serial.print(" | y: ");
  Serial.print(y);
  Serial.print(" | z: ");
  Serial.println(z);

  delay(100);//just here to slow down the serial output - Easier to read
}
```


Our code

```
//Analog read pins
const int xPin = A1;
const int yPin = A2;
const int zPin = A3;
int led = 13;

//The minimum and maximum values that came from
//the accelerometer while standing still
//You very well may need to change these
int minVal = 265;
int maxVal = 402;
int lastx;
int lasty;
int lastz;
int interval = 10;

//to hold the caculated values
double x;
double y;
double z;


void setup() {
  Serial.begin(9600);

  ReadAccel();
}

void loop() {

  if (millis() % 50 == 0) {
    lastx = x;
    lasty = y;
    lastz = z;
    Serial.println(lastx);
  }

  ReadAccel();

  if ((lastx <= interval + x && lastx > x - interval) &&
      (lasty <= interval + y && lasty > y - interval) &&
      (lastz <= interval + z && lastz > z - interval)) {

    if (millis() % 50 == 0) {
      Serial.println("quiet");
    }
  } else {
    if (millis() % 50 == 0) {
      Serial.println("em moc");
    }
  }
}

void ReadAccel() {
  //read the analog values from the accelerometer
  int xRead = analogRead(xPin);
  int yRead = analogRead(yPin);
  int zRead = analogRead(zPin);

  //convert read values to degrees -90 to 90 - Needed for atan2
  int xAng = map(xRead, minVal, maxVal, -90, 90);
  int yAng = map(yRead, minVal, maxVal, -90, 90);
  int zAng = map(zRead, minVal, maxVal, -90, 90);

  //Caculate 360deg values like so: atan2(-yAng, -zAng)
  //atan2 outputs the value of -π to π (radians)
  //We are then converting the radians to degrees
  x = RAD_TO_DEG * (atan2(-yAng, -zAng) + PI);
  y = RAD_TO_DEG * (atan2(-xAng, -zAng) + PI);
  z = RAD_TO_DEG * (atan2(-yAng, -xAng) + PI);

  //Output the caculations

  delay(10);//just here to slow down the serial output - Easier to read
}
```

We have tried reading the accelerometer with a smoothing code in order to avoid the noise or erratic reads of the sensor. Here you have the [link](https://www.arduino.cc/en/Tutorial/Smoothing) to the original code. Here you can see the adaptation of the code in order to make it work for our project with a 3 axis accelerometer.

```c

/*

  Smoothing

  Reads repeatedly from an analog input, calculating a running average
  and printing it to the computer.  Keeps ten readings in an array and
  continually averages them.

  The circuit:
      Analog sensor (potentiometer will do) attached to analog input 0

  Created 22 April 2007
  By David A. Mellis  <dam@mellis.org>
  modified 9 Apr 2012
  by Tom Igoe
  http://www.arduino.cc/en/Tutorial/Smoothing

  This example code is in the public domain.


*/


// Define the number of samples to keep track of.  The higher the number,
// the more the readings will be smoothed, but the slower the output will
// respond to the input.  Using a constant rather than a normal variable lets
// use this value to determine the size of the readings array.
const int numReadings = 10;

int readingsx[numReadings];      // the readings from the analog input
int readingsy[numReadings];      
int readingsz[numReadings];    
int readIndex = 0;              // the index of the current reading
int totalx = 0;                  // the running total
int averagex = 0;                // the average
int totaly = 0;                  // the running total
int averagey = 0;                // the average
int totalz = 0;                  // the running total
int averagez = 0;                // the average

int acelx = A3;
int acely = A2;
int acelz = A1;


void setup() {
  // initialize serial communication with computer:
  Serial.begin(9600);
  // initialize all the readings to 0:
  for (int thisReading = 0; thisReading < numReadings; thisReading++) {
    readingsx[thisReading] = 0;
    readingsy[thisReading] = 0;
    readingsz[thisReading] = 0;
  }
}

void loop() {
  // subtract the last reading:
  totalx = totalx - readingsx[readIndex];
  totaly = totaly - readingsy[readIndex];
  totalz = totalz - readingsz[readIndex];
  // read from the sensor:
  readingsx[readIndex] = analogRead(acelx);
  readingsy[readIndex] = analogRead(acely);
  readingsz[readIndex] = analogRead(acelz);
  // add the reading to the total:
  totalx = totalx + readingsx[readIndex];
  totaly = totaly + readingsy[readIndex];
  totalz = totalz + readingsz[readIndex];
  // advance to the next position in the array:
  readIndex = readIndex + 1;

  // if we're at the end of the array...
  if (readIndex >= numReadings) {
    // ...wrap around to the beginning:
    readIndex = 0;
    Serial.print(averagey);
    if (abs(averagex - 332) > 10)
      Serial. print("  !!!!!!!");
    Serial.println(" ");
  }

  // calculate the average:
  averagex = totalx / numReadings;
  averagey = totaly / numReadings;
  averagez = totalz / numReadings;
  // send it to the computer as ASCII digits

  delay(10);        // delay in between reads for stability
}

``` 