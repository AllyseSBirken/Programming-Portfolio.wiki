##10/3/16
Today, I started working on the spin-y thing for the pneumatic arm!

![](http://i.imgur.com/xoqyZnP.png)

I got it set up now I just have to test it.
Stupid Arduino is being stupid. 

##10/4/16
In first period, I finished my performance review. 
I also made 2 homeActions. 
One goes to the start page and the other goes to GameScene
 ```javascript

function homeAction() {
  try { 
    stage.getScene(stage.activeSceneName).resetScene(); 
  } catch(e) {
    console.log("no reset function");
  }
  stage.transitionTo('ConsoleOpeningScene');
}
function secondHomeAction() {
  try { 
    stage.getScene(stage.activeSceneName).resetScene(); 
  } catch(e) {
    console.log("no reset function");
  }
  stage.transitionTo('GameScene');
}
```

![](http://i.imgur.com/MymOAOE.png)

I also figured out how to get into the Solidworks Vault to get screen shots to put in my UI. 

##10/6/16
Today, I added images to my buttons.
Now you can see pictures of the Pneumatic Arm and Motion Machine when you are on GameScene. 
I also created demo code for the demo button.
I also (with the help of Liam) added in a loading page.
The loading page pops up when the demo is running. 
We tried to create a function that stopped the loading screen after the demo ended but that broke everything.
Hopefully, I will fix that tomorrow/ soon.
![](http://i.imgur.com/miMhRLP.png)

##10/7/16 
Today, I finished the stage.pause stuff aka completed the demo part. 
I also leaned about breakpoints when you hit F12.
They seem to be very useful later in my programming life. 
I finished my UI with the hardware!
Now off to work on console 13 and 7.

##10/10/16
Today, I started working on the UI for console 13.
The pre-existing code is REALLY confusing and it's dumb.
They made the UI so much harder than it really needed to be.
I really want to redo the whole UI but I feel like that would take too long.
I'm trying to fix it but it's being stupid and I am very frustrated. 
I just figured out what I am doing wrong.. I was adding things to the WRONG CONSOLES INDEX.
I strongly dislike everything at the moment. 

##10/11/16
Today I started the hardware side of the console because the UI is too messed up.
Anna got the fishy tank spinning and I changed the code so now you can input different values to alter the speed.
I also wrote code for the magnetic vortex and hopefully it works.
I didn't get to try it out.

##10/13/16
Today, the consoles were moving around to create more working space so I helped move things around. 
The consoles are now against the wall where a line of computers used to be.

##10/14/16
We got all of the mechanisms working (kind of).
We are having issues with the pistons. 
3 of them work and 2 work occasionally.
There is probably something wrong with the electrical/wiring side.

##10/17/16
I worked on the hardware all of class.
I also rewired a ton and that made the pistons work.
There were some sensors and drivers plugged into the wrong Arduino board and that is why some of the pistons weren't working.

##10/18/16 
I tried to add in the last piston because Will may have found the correct pin for it.
The side of the piston is shattered so its kind of scary making it go.
Hopefully it doesn't explode into pieces/gets replaced soon!
We also got rid of the center game because it was consistently in the way. 

![](http://i.imgur.com/OG08BOL.jpg)

##10/20/16
This morning, we figured out how to get the last piston to move.
Now all of the hardware (that we have) works (for the most part). 
I came across an issue with one of the sensors.
I wanted to use it at the end of SpinnyLifter but the code is on AMIB 1 and the sensor plugged into AMIB 2.
I feel like there is probably a way to do it but I am not entirely sure right now. 

##10/21/16
Today, I added values to the swishy boats.
They all work and the values run correctly.
Initially, the acceleration was really slow so I changed it to go faster.
Hint: when you check values, you type in value NOT event when in the state. 
I also learned how to use the air compressor. 

##10/24/16
The SpinnyLifters were jamming into each other (mechanically) so I altered them so they wouldn't crash into each other.
This took all period.

##10/25/16 
I wasn't in class today because I was at the Riviera Robotics Presentation.

##10/27/16
Today, I pushed all of console 13's hardware code to GitHub.
I also moved to working on console 7. 
Console 7 is a nightmare and everything isn't plugged in correctly.
Also, the on/off switch is hard to reach so that is a major issue. 