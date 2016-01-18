##Photo Resistors  
  
1.  Open Github desktop, open Arduino102, switch to ‘master’ branch, sync, switch to your branch, click ‘update from master’
  
1.  Measure the resistance of the photo resistor when it is dark and when it is light. What does it measure?
  
1.  Open the ‘Arduino’ IDE, then open ArduBlock
  
1.  Find the ‘Program’ block with ‘Setup and Loop’ and place it. 
  
1.	We need to create a variable and set it using the analog pin that is reading the photo resistor voltage.
  1.  Put ‘Set Number Variable’ block inside your loop.
  1.  Put ‘Number Variable Name’ block in the variable slot of the ‘Set Number Variable’ block. Name the ‘Number Variable Name’ block something else.
  1.  Select ‘Pins’ from the menu on the left. Select ‘Analog Pin #’ block. Put it in the ‘Value’ slot of the ‘Set Number Variable’ block.
  1.  Select ‘Variables/Constants’. Select the ‘1’ block. Place it in the slot for the ‘Analog Pin #’ block. Change the ‘1’ to the port number that is reading the photo resistor voltage from your circuit.

1.  Use an ‘if’ block to test if your variable is less than 350. If it is not then Turn on an LED. Test your circuit, the light should turn off when you put your finger over the photo resistor.
  
1.  Look at your code in the Arduino IDE that your ArduBlock code created. And answer the following questions:
  1.  What line of code corresponds to the ‘Set Number Variable’ Block?
  1.  What function call was used for ‘Analog Pin #’ block? What does it do?
  1.  What line of code corresponds to the ‘test’ part of your if block? 
  1.  Change the name of your variable and upload the code again and see how the code changed.
  1.  Change the value that the photo resistor voltage is compared against in the Arduino code only, not using Ardublock. What happens if this value is too low, too high?
  1.  Read the voltage between the analog input and ground with a voltmeter? What does it read when it is light? When it is dark?
  1.  Why is the value in code around 300 or 400 and not 2.0 or 3.0 like the actual voltage reads?

1.  Replace the LED circuit with a buzzer circuit. Use the ‘Tone’ block to make a sound when the light is turned off.

##Push your changes to Github  
1. Save your code in the Arduino IDE. Make sure it is saved inside your Arduino102 directory.  
    
1. Open Github Desktop and select Arduino102 on the left.  
  
1. Make sure your branch is selected. Select the 'Changes' tab near the top of the screen. 
  
  ![Commit](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopChanges.png)  
  
1. Enter some text to name your commit in the 'Summary' box near the bottom of the screen. Then press the 'Commit to (your name)' button. 
  
  ![Commit](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopCommitFields.png) 
  
1. Press the 'Sync' button in the top right-hand corner of the screen.  
  
  ![Sync Button](https://github.com/randyshirts/Arduino101/blob/master/Screenshots/GithubDesktopSyncButton.png)  
  
1. All finished!  
 