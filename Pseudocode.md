int melodyduration = 120000; // duration of the melody (2min)

int melody = ; //variable where we will upload the melody

int brushing = 0; //variable to check if the kid is brushing

int speaker = 9; // the speaker will be connected to pin 9

int smovement = 10; // the movement sensor will be connected to pin 10

int hasbrushed = 0; //variable to check if the kid has brushed

int brushingrange = 43200000; //time between brushing (12hours)


void setup(){

     pinMode (smovement, INPUT);

     pinMode (speaker, OUTPUT);
}


void loop(){

brushing=digitalRead(smovement); 

//we check if the toothbrush is moving to see if the kid is brushing his teeth

if (brushing == 1){  // if the kid is brushing the hasbrushed variable changes to 1 and the melody starts to play
hasbrushed=1;

    for (int i=0; i<=melodyduration;i++){ 

//if the time is equal to the melodyduration it stops the song by changing the brushing variable to 0

        playmelody

            if (i==melodyduration){

             brushing =0;
}
}
}
if (has brushed){

int time = millis();

   if (time == brushingrange){

       change color and vibration
}
}
}



