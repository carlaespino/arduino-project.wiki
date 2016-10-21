# SONG'S CODE

int melodyduration = 120000;
int melody = ;
int brushing = 0;
int speaker = 9;
int smovement = 10;
int hasbrushed = 0;
int brushingrange = 43200000;

void setup(){
     pinMode (smovement, INPUT);
     pinMode (speaker, OUTPUT);
}

void loop(){
brushing=digitalRead(smovement);
if (brushing == 1){
hasbrushed=1;
    for (int i=0; i<=melodyduration;i++){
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



