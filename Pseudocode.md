In this page you can find the pseudocode we have developed for the Tomabrush project.
The code is divided in 3 main code blocks which are: change state, check motion and brushing.

The change state code consists on a code that changes the state of the Tomabrush every 6 hours. We have established 3 states (happy, neutral and angry) which correspond to a value (0, 1 and 2). It starts from happy to angry passing by neutral state. When it gets to angry state it won't change its state until the kid brushes his teeth.

The check motion code consists on the code part that reads the accelerometer values and checks if the kid is brushing his teeth.

The brushing code is the part of the code that plays the song while the kid is brushing his teeth and counts the brushing time to check if the kid has brushed his teeth properly during 2 minutes.

```c

int led1 = 10;
int led2 = 11;
int state = 0; // happy 0 , neutral 1, angry 2
int vibromotor;
int start = 0;
const int motorPin = 3; //vibration motor transistor is connected to pin 3

int h6 = 6 * 60 * 60 * 1000;
int m30 = 30 * 60 * 1000;
int m2 = 2 * 60 * 1000;

Void setup() {
  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
  mySerial.begin (9600);
  //PlayMp3Message: hello! let’s start brushing your teeth!!;

}

Void loop() {

  //--------------CHANGE STATE--------------//

  state = constrain(state, 0, 2);

  if (millis() % h6 == 0) { //Every 6 hours change the state from happy to angry. It will stay angry until the kid brushes his teeth.
    state++;
  }
  if (state == 0) { //happy state
    digitalWrite(led1 = HIGH);
    digitalWrite(led2 = LOW);
  }
  if (state == 1) { //neutral state
    digitalWrite(led2 = LOW);
    digitalWrite(led1 = LOW);
  }

  if (state == 2) { //angry state
    digitalWrite(led2 = HIGH);
    digitalWrite(led1 = LOW);
    //claims for attention every hour and vibrates
    if (millis() % 3600000 == 0) {
      play mp3;
      adviseMessage;
      digitalWrite (motorPin, HIGH); //vibrate
      delay (1000); //delay one second
      digitalWrite (motorPin, LOW);
    }
  }
  
  //----------CHECK MOTION----------------//

  Read Accelerometer to assign a brushing value (0 or 1)

  //----------BRUSHING CODE----------------//

  if (start brushing) {
    start = millis();
  }
  if (brushing == 1) {
  if (millis() - start >= m2) {
      state = 0; //change to happy state
      //Stop music;
      //Play mp3 = Nice job!;
    }
  }
  if (stopbrushing) {
    if (millis() - start < m2) {
      state = 2;
      //Play mp3 = You should keep brushing your teeth!;
    }
   }
  }

```