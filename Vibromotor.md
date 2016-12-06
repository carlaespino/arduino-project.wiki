```c
/*
  Vibrate

  Turns a Vibromotor on for one second, then off for 5 seconds, repeatedly.
  
  This code is in the public domain.

  Code copied from the Arduino Cookbook by Michael Margolis 
  
  created 2013
  By Michael Margolis
  modified 6 Dic 2016
  by Hans Lopez, Margalida Rius and Carla Espino

*/

/*
  vibrate sketch
  vibrate for one second every minute
*/

const int motorPin = 3; //vibration motor transistor is connected to pin 3

void setup() {
  pinMode (motorPin, OUTPUT);
}

void loop() {
  digitalWrite (motorPin, HIGH); //vibrate
  delay (1000); //delay one second
  digitalWrite (motorPin, LOW);
  delay (5000); //wait 5 seconds
```