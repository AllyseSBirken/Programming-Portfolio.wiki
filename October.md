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