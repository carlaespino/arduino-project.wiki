One of the main functions of Tomabrush is to play a song during two minutes. To play the song it must detect the motion done by the kid when he gets the brush.
From that moment the movement is controlled with a value average. If the average gives us values between an assigned rank, then the movement is real, and if not it is false. This allows us to detect a much reliable motion, and if the kid stops during a short instant, the music does not stop playing.


![Average](https://github.com/carlaespino/arduino-project/blob/3130ebbb4a637079c2434ea0632fd1ae9040a0bf/roda.jpg)


Besides playing music when the kid brushes his teeth, Tomabrush will also give messages when he makes the task successfully, and also in the opposite case. This is possible with the control of the time: once two minutes have passed since the start of brushing, Tomabrush gives a message of "nice job!". Otherwise it warns that kit should continue brushing his teeth.
In addition, the timing serves to change the state of the Tomabrush, which changes every six hours: from happy, to neutral and then angry. It changes the angry state when kid brushes again, passing automatically to the happy state.


![Drawing](https://github.com/carlaespino/arduino-project/blob/b3e9f985f4814f0fa6f74466c8384f20419fb017/Escanear%201petit.jpg)


Finally, another product main function is exercised by the vibromotor. Thanks to vibromotor Tomabush can vibrate when it is in the angry state, in order to catch the kid attention. Here we have a drawing where you can see the product shape and the different components that are placed inside.


![Drawing](https://github.com/carlaespino/arduino-project/blob/710e8dfcc4f7dff9501bdd3cf9bd6b730c097488/Escanearpetit.jpg)


