# Here are some common FAQs:

### What does the Red Circle on the Homepage signify?
* The red circle signifies the Robot is not connected to the Application via Bluetooth. If this button appears, ensure the robot is powered and that check it’s Bluetooth connection. Also, ensure Bluetooth is on for the mobile device. 
### What does the Green Circle on the Homepage signify? 
* The green circle signifies the robot is accurately connected to the mobile application via Bluetooth.
### How do the voice commands work? 
* In order to execute a voice command, use the Voice command button to begin recording. Also, click the button when you’re finished recording. The recorded speech will be turned into text and the message will appear on the screen. If the speech is one of the recognized commands of the robot, the robot will execute a command a popup will come up showing the command the robot has just executed. 
### What cloud service does the app run on?
* AWS
### How does the app receive cloud messages?
* The app uses Amazon Gateway Rest API paired with AmazonDB to retrieve the most recent gesture or voice command from the cloud.
### How does the robot receive messages?
* The robot is connected over Bluetooth to the app. It is sent the command through that communication pathway.
### Do I need to be connected to Wifi in order for this app to work?
* Yes, as the cloud server depends on Wifi for retrieval of commands

