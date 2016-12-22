In order to play mp3 files with Arduino we have incorporated a module with a simplified output directly to the speaker. Also you can add buttons and other devices to control it. Before getting to the final code we have tried different codes that you can see below. 

### DfPlayer Mini PinOut

Here you have an image from [this website](https://www.dfrobot.com/wiki/index.php/DFPlayer_Mini_SKU:DFR0299#GetStarted_example_in_the_library) that shows which is the position of all the pins of the module. For our application we just use: the spk_1, spk_2 to connect the speaker; the gnd, the VCC as the input voltage to connect it to the 5 volts arduino pin and RX and TX which are the serial output pins. 

![DfPlayer](https://github.com/carlaespino/arduino-project/blob/master/dfplayer.png)

### MP3 Player code with buttons

Here you can read one code that we tried which uses a dfplayer, a speaker and 3 buttons to play or pause the music and change to the previous or next song. We got downloaded this code from [this website](http://educ8s.tv/arduino-mp3-player/) which has a video tutorial that shows you how to wire every component used.

```c
//code from
//http://educ8s.tv/arduino-mp3-player/

#include "SoftwareSerial.h"
SoftwareSerial mySerial(10, 11);
# define Start_Byte 0x7E
# define Version_Byte 0xFF
# define Command_Length 0x06
# define End_Byte 0xEF
# define Acknowledge 0x00 //Returns info with command 0x41 [0x01: info, 0x00: no info]

# define ACTIVATED LOW

int buttonNext = 2;
int buttonPrevious = 4;
boolean isPlaying = false;
const int motorPin = 3; //vibration motor transistor is connected to pin 3



void setup () {


  pinMode(buttonNext, INPUT);
  digitalWrite(buttonNext, HIGH);
  pinMode(buttonPrevious, INPUT);
  digitalWrite(buttonPrevious, HIGH);

  mySerial.begin (9600);
  delay(1000);
  playFirst();
  isPlaying = true;

}

void loop () {

  digitalWrite (motorPin, HIGH); //vibrate
  delay (1000); //delay one second
  digitalWrite (motorPin, LOW);
  delay (5000); //wait 5 seconds

  if (millis() % 20000 == 0)
  {
    if (isPlaying)
    {
      playNext();
    }
  }

  if (digitalRead(buttonPrevious) == ACTIVATED)
  {
    if (isPlaying)
    {
      playPrevious();
    }
  }
}

void playFirst()
{
  execute_CMD(0x3F, 0, 0);
  delay(500);
  setVolume(21);
  delay(500);
  execute_CMD(0x11, 0, 1);
  delay(500);
}

void pause()
{
  execute_CMD(0x0E, 0, 0);
  delay(500);
}

void play()
{
  execute_CMD(0x0D, 0, 1);
  delay(500);
}

void playNext()
{
  execute_CMD(0x01, 0, 1);
  delay(500);
}

void playPrevious()
{
  execute_CMD(0x02, 0, 1);
  delay(500);
}

void setVolume(int volume)
{
  execute_CMD(0x06, 0, volume); // Set the volume (0x00~0x30)
  delay(2000);
}

void execute_CMD(byte CMD, byte Par1, byte Par2)
// Excecute the command and parameters
{
  // Calculate the checksum (2 bytes)
  word checksum = -(Version_Byte + Command_Length + CMD + Acknowledge + Par1 + Par2);
  // Build the command line
  byte Command_line[10] = { Start_Byte, Version_Byte, Command_Length, CMD, Acknowledge,
                            Par1, Par2, highByte(checksum), lowByte(checksum), End_Byte
                          };
  //Send the command line to the module
  for (byte k = 0; k < 10; k++)
  {
    mySerial.write( Command_line[k]);
  }
}
```

### Using the DFPlayer_Mini_Mp3 Library

Tomabrush required to select which mp3 file we want to play and we weren't able to figure out how to do it with this code so we looked for other examples. We found a library that has lots of pre-coded functions such as play(filenumber), pause(), playnext(), etc which is very easy to use; you can download it in this [link](https://github.com/DFRobot/DFPlayer-Mini-mp3). Once you have downloaded the library you have to unzip the folder and save it in /Arduino/libraries. Then you just have to close and open arduino again. 

In order to include the library in your code you just have to do it going to program/includelibrary or writing this with the file name.

```c

#include <DFPlayer_Mini_Mp3.h>

```
##### How to save the mp3 files in the MICROSD card

You have to create a folder named "mp3" and save the files with this codification "0001.mp3", "0002.mp3", etc.

##### Connection Diagram
![Connection Diagram Df Player](https://github.com/carlaespino/arduino-project/blob/master/esquemas/dfplayercircuit.jpg)

##### Library functions
Here you can see some of the functions that this library offers.

```c
   mp3_play ();		//start play
   mp3_play (5);	//play "mp3/0005.mp3"
   mp3_next ();		//play next
   mp3_prev ();		//play previous
   mp3_set_volume (uint16_t volume);	//0~30
   mp3_set_EQ ();	//0~5
   mp3_pause ();
   mp3_stop ();
   void mp3_get_state (); 	//send get state command
   void mp3_get_volume ();
   void mp3_get_u_sum ();
   void mp3_get_tf_sum ();
   void mp3_get_flash_sum ();
   void mp3_get_tf_current ();
   void mp3_get_u_current ();
   void mp3_get_flash_current ();
   void mp3_single_loop (boolean state);	//set single loop
   void mp3_DAC (boolean state);
   void mp3_random_play ();

```

In our code we have only used few of the functions that this library offers. 
First of all, the function mp3_play(); that lets you play the song that you want to by writing the number of the song file (if it is called "0001" you have to write mp3_play(1);). Also we have used the mp3_stop(); function in order to stop the mp3 before its end. Finally, in order to establish the volume of the speaker, we have used the mp3_set_volume(number); in the setup because we want the same volume all the time; The value has to stay between 0 and 30.