Here we have written the tomabrush pseudocode:
```
int Happy=0;
Void setup() {

}
 
Void loop(){
 
if (StartButtonPressed==TRUE){
 Happy=1;
 if (millis()%10000==0){
message: hello! let’s start brushing your teeth!!
}
}
//--------------CHANGE STATE--------------//
//Assign a happy and neutral start millis in order to count the HappyState and NeutralState active time     
 if (HappyState passa de 0 a 1){
happystart = millis();
}

 if (NeutralState passa de 0 a 1){
neutralstart = millis();
}

//When it has been on HappyState for 3 hours straight change to NeutralState
if(millis()-happystart = 3hores){
 happy =0;
 Neutral=1;
}
//When it has been on NeutralState for 3 hours straight change to AngryState
if(millis()-neutralstart = 3hores){
 Neutral = 0;
 Angry=1;
}

//----------BRUSHING CODE----------------//

if (movement==true){


 
        	If (BRUSHING==TRUE){


	           Int lastcountingseconds=startcountingseconds;   
                    	
                    	If (laststartcountingseconds<startcountingseconds){
                               	   Secondsbrushing=secondsbrushing+(laststartcountingseconds-startcountingseconds);
                    	}
                    	
                    	If (Secondsbrushing>=120){
 
                               	HAPPYSTATE ON;
                    	}
 
                    	If (secondsbrushing-3<lastsecondbrushing
 	
        	
        	}


}
 
                    	for (int secondsbrushing; laststartcountingseconds<startcountingseconds;secondsbrushing++);
                    	
                    	        	If (lastsecondsbrushing-30<=secondsbrushing){
                    	                    	ANGRYSTATE ON;
 
                    	                               	for (int secondsNObrushing; laststartcountingseconds<startcountingseconds;secondsNObrushing++){
 
                                                                   	if(lastsecondsNObrushing+5<lastsecondNObrushing){
 
                    	                               	        	Advice;
                                                       	}
                    	
 










if(Angry==1){
rgb = red
every hour claim for attention
}


if(Happy==1){
rgbled = yellow
}


if(Neutral==1){
rgbled = nocolor
}

```