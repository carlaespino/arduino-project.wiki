```
/*
  Vibrate

  Turns a Vibromotor on for one second, then off for 5 seconds, repeatedly.
  
  This code is in the public domain.

  modified 6 Dic 2016
  by Hans Lopez, Margalida Rius and Carla Espino

        Copyright:	DFRobot
 	name:		DFPlayer_Mini_Mp3 sample code
 	Author:		lisper <lisper.li@dfrobot.com>
 	Date:		2014-05-30
 	Description:	connect DFPlayer Mini by SoftwareSerial, this code is test on Uno
 			Note: the mp3 files must put into mp3 folder in your tf card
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
  delay (5000); //wait 59 seconds
```