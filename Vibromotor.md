Here you can see the code we used to test the vibromotor. It works like a led.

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

const int motorPin = 3; //vibration motor transistor is connected to pin 3

void setup() {
  pinMode (motorPin, OUTPUT);
}

void loop() {
  digitalWrite (motorPin, HIGH); //vibration on
  delay (1000); //delay one second
  digitalWrite (motorPin, LOW); // vibration off
  delay (5000); //wait 5 seconds
```

We have decided not to add the vibromotor to the final code, we would add it in the future to improve the product.