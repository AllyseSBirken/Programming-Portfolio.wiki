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