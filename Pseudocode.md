Here we have written our pseudocode:
```

Void setup() {

}

Void loop() {

  if (StartButtonPressed == TRUE) {
    Happy = 1;
    if (millis() == 1000) { //After 1 second of starting the tomabrush
      PlayMp3Message: hello! let’s start brushing your teeth!!
    }
  }
  //--------------CHANGE STATE--------------//

  //Assign a happy and neutral start millis in order to count the HappyState and NeutralState active time
  if (HappyState passa de 0 a 1) {
    happystart = millis();
  }

  if (NeutralState passa de 0 a 1) {
    neutralstart = millis();
  }

  //When it has been on HappyState for 3 hours straight change to NeutralState
  if (millis() - happystart = 3hores) {
    Happy = 0;
    Neutral = 1;
  }
  //When it has been on NeutralState for 3 hours straight change to AngryState
  if (millis() - neutralstart = 3hores) {
    Neutral = 0;
    Angry = 1;
  }

  //----------BRUSHING CODE----------------//
  if (movement == TRUE) {

    Happy = 1; //Change the state to happy when the kid takes the tomabrush
  }
    If (brushing == TRUE) {

      int startBrushing = millis();

      If (millis() - startBrushing >= 2min) {
        Happy = 1;
      }
      If (millis() - startBrushing < 2min) {
        PlayMp3 = You Should keep brushing your teeth!!

      }
    }

    if (Angry == 1) {
      rgb = red;
      //claims for attention every hour and vibrates
      if (millis() % 3600000 == 0) {
        play mp3;
        adviseMessage;
        vibromotor=HIGH;
      }
    }

    if (Happy == 1) {
      rgbled = yellow;
    }

    if (Neutral == 1) {
      rgbled = nocolor;
    }

    ```