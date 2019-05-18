Overall, the final design for the project was a major success. I was able to successfully incorporate all of the 6 IR sensors (2 used for rep counting and 4 used for proper rep measurements) to accomplish my original goals for the project. I was then also able to display the reps on an LCD screen, which updates in real time. While at first the LCD may seem to be in an awkward spot, I decided to put it there for the demo video so that the user could perform a rep and the viewer could see both the rep and the LCD. Obviously a final product would have the display placed above the users head while facing down for the user to always see, but I chose this orientation simply for demonstration purposes in the demo video below. Likewise I was able to utilize a piezo speaker to indicate to the user if they are performing an incorrect rep. This is done by having the piezo speaker make a high-pitched noise to indicate that the user is leaning to for to the  Lastly, I was also able to incorporate the force-sensitive resistors to detect that the bar has been removed from its rest position and to initiate the rep counting loop of the code.

Below is the circuit design for the system. Note that two Arduinos were used, one being for the rep counting and the other for the rep alignment. This was done because there were some issues in the code with the rep alignment not always working well with the loop of the rep counting, so separating the two actually led to more consistent results. This explains why i have to files for code in the "Code" section of this GitHub. The "proper rep" code is used for the Arduino Uno and the "rep counting" code is used for the Arduino Mega. 

![image](https://user-images.githubusercontent.com/34255574/57967753-80ee4200-7930-11e9-95b5-d2b509643ff1.png)


While the project overall was a success, there were a few things that I was unable to incorporate into the embedded system. I was unable to use the linear actuators to create an emergency spotter function, simply because I could not get my actuators to work properly. I also was unable to get the user input to work with the LCD, which then meant that I was unable to take the rep counter and convert a user-inputted rep weight and the rep counter to create some arbitrary "score." Nevertheless, the project succeeded in achieving its initial goals. A demo of this project can be seen below:


Click below to watch the demo

[![Alt text](https://img.youtube.com/vi/ZEcPLFcOcdM/0.jpg)](https://www.youtube.com/watch?v=ZEcPLFcOcdM)



