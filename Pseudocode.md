Here we have written the tomabrush pseudocode:
```
Int startcountingdays=1;
Int startcountingminutes=1;
Int startcountingseconds=1;
Int secondsBRUSHING=1;
Int firstsecondbrushing=1;
 
 
Void setup() {
 


}
 
Void loop(){
 
if (start button pressed==true){
¿! start arduino !? 
 if (millis()%10000==0){
message: hello! let’s start brushing your teeth!!
}
}
 
If (millis()%86400000==0){
 
numdays=numdays+1
}
 
If (millis()%60000==0){
 
numminutes=numminutes+1
}
 
If (millis()%1000==0){
 
Startcountingseconds++
}
 
 
 
 
        	if(HAPPYSTATE==TRUE){
 
                    	if(millis/startcountingdays==21600000){
 
                               	NEUTRALSTATE ON;
                    	}
        	}
 
        	if(NEUTRALSATE==TRUE){


                    	if(millis/startcountingdays==43200000){
 
                               	ANGRYSTATE ON;
                    	}
}
}      	
 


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
                    	
 










void angry(){
rgb = red
every hour claim for attention
}


void happy(){
rgbled = yellow
}


void neutral(){
rgbled = nocolor
}

```