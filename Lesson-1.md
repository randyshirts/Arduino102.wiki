**Learn About How Photo Resistors or Light Dependant Resistors(LDRs) Work**  
Click the links to watch each video  
<a href="https://www.youtube.com/watch?v=o4Kb8qSsX0o" target="_blank">DA Physics Photo Resistor</a>  
  
**Learn what LDRs can be used for**  
<a href="https://www.youtube.com/watch?v=GU1F-EgXFAQ" target="_blank">Street Lights</a>  
<a href="https://www.youtube.com/watch?v=BNfGoy5dqbg" target="_blank">Laser Trip-wire Circuit</a>  
<a href="https://www.youtube.com/watch?v=ppkMosS0PoI" target="_blank">Light Tracker</a>
      
**Read the lesson**  
[Lesson6.pdf](https://github.com/randyshirts/Arduino102/blob/master/Lesson6_PhotoResistor.pdf)    
    
**Play with the circuit simulator**  
Circuit Simulator - right-click the link and select 'open in new tab'  
<a href="http://lushprojects.com/circuitjs/" target="_blank">Circuit Simulator</a>  
  
_Light up an LED when reistance is low. Use a pot to simulate a photo resistor_    
  
1. Click the link that says 'Click here to open the simulator in a full window'    
  
1. Go to 'circuits' and select blank circuit at the bottom.  
  
1. Make your circuit look like the following picture  
![Photo Resistor](https://github.com/randyshirts/Arduino102/blob/master/Circuit_06/Photoresistor%20sim%20using%20pot.jpg)
  
1. Go to 'draw', the voltage sources are in the 'inputs and sources' - Select 'Voltage Source (2-Terminal)'  
  
1. You have to click and drag to place each part at the spot where you want to place them, to move a component after it is placed press the space bar then click on the object and drag it.  
    
1. The resistors are the 2nd item on the list under draw.  Right-click on it and change the resistance to 330.   
     
1. The LEDs are in the 'Outputs and labels' section under draw.  
    
1. The potentiometer is in the 'Passive Components' section. Right-click on it and change the resistance to 500.  
   
1. Use wires (first item in the draw list) to connect your parts.  
     
1. Change the resistance of the pot by changing the slider on the right side of the screen. This is what the photo resistor does when it senses light. The higher the resistance the lighter it is. Low resistance means it is dark.   
  
1. Does your circuit light up? (LEDs only work if you have the positive and negative ends hooked up correctly) if not try disconnecting your power source by deleting the wires connected to it (right-click on the wire and select delete)
then press space bar, then select one end of the power source and drag it until it turns around.  
     
1. The LED should light up red after you reconnect the wires.  
  
1. After you get it to light you can change the color of the LED by right-clicking on the LED and selecting 'edit' then put 1's and 0's in the color boxes to make the color you want.  
  
**Build the circuit from the lesson**  
  
1. This circuit works by reading the voltage across the photo resistor using an analog port, then turning on the light at a brightness that corresponds to the voltage read by the analog port. The LED brightness is changed by sending out a [PWM](http://makezine.com/2011/06/01/circuit-skills-pwm-pulse-width-modulation-sponsored-by-jameco-electronics/) signal out of a digital port using [AnalogWrite](https://www.arduino.cc/en/Reference/AnalogWrite).  
       
1. Refer to the [lesson 6 pdf](https://github.com/randyshirts/Arduino102/blob/master/Lesson6_PhotoResistor.pdf) for instructions
  
1. Build the circuit in the lesson from the step above.  
  
1. Build the code and upload it to your Arduino board. The code can be pulled from this github repository by doing the following:  
  
  1. Open Github desktop on your computer.  
  
  1. Select Arduino102 on the left side. 
    
  1. Select the 'master' branch  
    
  1. Click the 'Sync' button on the right. 
  
  1. Make sure your branch is selected and not 'master'  
    
  1. Click 'Update from Master'  	   
  
  1. Open Atmel Studio and open the 'Circuit6' project in your Arduino102 directory on your computer.  
    
  1. Read through the code for 'Circuit 6' and try to understand as much as you can. Pay special attention to the manualTune function.   

  1. Trace through your circuit and double-check everything is correct.
  
  1. Plug in your board to your computer.  

  1. Select 'Visual Micro' from the menu bar at the top of the screen. 
    
  1. Select the COM port with the highest number. (If all you have is 1 and 2 your board isn't showing up on your computer - make sure your cable connections are good)  
    
  1. Change from 'debug' to 'release'  
    
  1. Press the green arrow to upload. Check the output to make sure upload succeeded.  
    
  1. Try putting your hand over the photo resistor to see if your light changes brightness.
    
  1. Adjust the 'map' function call inside of the manualTune function to make the light turn off completely when there is no light.  
    
  1. Adjust the 'map' function call inside of the manualTune function to make the light turn on when there is no light.  
    
  1. Open 'Github desktop' and press the 'Changes' tab at the top of the screen.  
    
  1. Enter something into the 'Summary' field. Then press the 'Commit to (your branch name)' button.  
    
  1. Press the 'Sync' button.       
    
1. Change the circuit and the code by:  
  
  1. Use a buzzer to make a sound when the light goes off (hint: use <a href="https://www.arduino.cc/en/Reference/AnalogWrite" target="_blank">AnalogWrite</a> to make the buzzer make a sound). Remember that the piezo buzzers need more current than LEDs.   
    
  1. Make the circuit that you designed in the simulation with the redboard.

  1. Connect a switch to turn the device on and off. 
  
##Push your changes to Github  
1. Save your code in Atmel Studio. Make sure it is saved inside your Arduino102 directory.  
    
1. Open Github Desktop and select Arduino102 on the left.  
  
1. Make sure your branch is selected. Select the 'Changes' tab near the top of the screen. 
  
  ![Commit](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopChanges.png)  
  
1. Enter some text to name your commit in the 'Summary' box near the bottom of the screen. Then press the 'Commit to (your name)' button. 
  
  ![Commit](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopCommitFields.png) 
  
1. Press the 'Sync' button in the top right-hand corner of the screen.  
  
  ![Sync Button](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopSyncButton.png)  
  
1. You are finished! Great work!  
 
    