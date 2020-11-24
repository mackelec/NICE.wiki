## Setting up Arduino IDE for Official STM32duino

### Portable Mode

 -  I prefer portable mode, not just because I prefer the portability but also because I can segregate libraries etc.
 1.  Download the arduino install ZIP file from https://www.arduino.cc/
     -  Select Software then Downloads

![arduino ZIP install](https://github.com/mackelec/NICE/blob/main/arduino/images/arduino%20download.PNG)

 2.  Unzip the arduino into somewhere were you'd like to run it from  #### Do Not Run it Yet ####
 3.  Rename the arduino folder to something useful.
 4.  Add a NEW folder under the arduino folder and rename it "portable"


![install 3](https://github.com/mackelec/NICE/blob/main/arduino/images/arduino3.PNG)

####  Now you can run arduino ####

  - run arduino by right clicking on 

![Arduino launch](https://github.com/mackelec/NICE/blob/main/arduino/images/Arduino_run.PNG)


####  Adding STM32 info Manager URL

  -  Navigate to Files - Preferences.
  -  paste in the following URL https://github.com/stm32duino/BoardManagerFiles/raw/master/STM32/package_stm_index.json

![install 4](https://github.com/mackelec/NICE/blob/main/arduino/images/arduino4.PNG)


![install 5](https://github.com/mackelec/NICE/blob/main/arduino/images/arduino5.PNG)



#### Installing the STM32 boards ####

  -  Navigate to Tools, Board, Board Manager


![install 6](https://github.com/mackelec/NICE/blob/main/arduino/images/arduino6.PNG)

  -  Scroll down and find STM32
  -  Install it.
    - It will download all the required files and could take a little while.

![install 7](https://github.com/mackelec/NICE/blob/main/arduino/images/arduino7.PNG)

####  ALL DONE

####  Where to place libraries

  -  Place libraries under the portable - sketchbook - Libraries
  -  Source can go where ever you want.
  -  You need to create a shortcut to the Arduino.exe

![Library Location](https://github.com/mackelec/NICE/blob/main/arduino/images/arduino_Libraries.PNG)