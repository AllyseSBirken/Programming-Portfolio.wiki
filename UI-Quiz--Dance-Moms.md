This is my code for my Dance Mom's UI: 
``` javascript
'use strict';


var floor = Math.floor;
var stage = new Stage();
// variables for scenes
var openingScene,
oneButtonScene, oneButtonDescScene,
twoButtonScene, twoButtonDescScene,
threeButtonScene, fourButtonScene, fiveButtonScene, sixButtonScene, labelScene, endingScene;

function preload() {
}


function setup() {
  resizeCanvas(windowWidth, windowHeight);

  initMenuVariables();
  var oneButtonName = ["Start"];
  var oneButtonAction = [button1Action];
  oneButtonScene = new ButtonsScene("Welcome!", // title (string)
                                      "Click the button below to begin", // sub title (string)
                                      oneButtonName, // button namesSSS (array of strings)
                                      oneButtonAction, // button actionsSSS (array of methods)
                                      null, // home button action
                                      null); // next button action
  stage.addScene('OneButtonScene', oneButtonScene);
  
  var buttonScene2 = ["Let's Begin"];
  var oneButtonDescAction = [button1DescAction];
  oneButtonDescScene = new ButtonsScene("Question:",
                                          "Do you know everything about the TV show Dance Moms?",
                                          buttonScene2,
                                          oneButtonDescAction,
                                          homeAction,
                                          null);
  stage.addScene('OneButtonDescScene', oneButtonDescScene);
  
  var buttonNames = ["Chloe", "Maddie"];
  var buttonActions = [twoButtonAction1, twoButtonAction2];
  
  twoButtonScene = new ButtonsScene("Who is Abby's Favorite (Season 1-5)",
                                      null,
                                      buttonNames,
                                      buttonActions,
                                      homeAction,
                                      nextAction);
  stage.addScene("TwoButtonScene", twoButtonScene);
  
  var buttonDescActions = [twoButtonDescAction1, twoButtonDescAction2];
  twoButtonDescScene = new ButtonsScene("Two Button Scene",
                                          "This is a scene with two buttons\nthe space can be used to describe some action or principles.",
                                          buttonNames,
                                          buttonDescActions,
                                          null,
                                          nextAction);
  stage.addScene("TwoButtonDescScene", twoButtonDescScene);
  
  var button3Names = ["Kendall", "Jojo", "Kalani"];
  var button3Actions = [threeButtonAction1, threeButtonAction2, threeButtonAction3];
  threeButtonScene = new ButtonsScene("Who was the only girl who had\nto audition for the show?",
                                        null,
                                        button3Names,
                                        button3Actions,
                                        null,
                                        nextAction);
  stage.addScene("ThreeButtonScene", threeButtonScene);
  
  var button4Names = ["Paige", "Nia", "Chloe", "Mackenzie"];
  var button4Actions = [fourButtonAction1, fourButtonAction2, fourButtonAction3, fourButtonAction4];
  fourButtonScene = new ButtonsScene("Who dropped their hat in a group\ndance in season 5?",
                                      null,
                                      button4Names,
                                      button4Actions,
                                      null,
                                      nextAction);
  stage.addScene("FourButtonScene", fourButtonScene);

  var button5Names = ["Bobby", "Mochi", "Fluffy", "Cathy", "Broadway Baby"];
  var button5Actions = [fiveButtonAction1, fiveButtonAction2, fiveButtonAction3, fiveButtonAction4, fiveButtonAction5];
  fiveButtonScene = new ButtonsScene("What is the name of Abby's\ndog?",
                                     null,
                                     button5Names,
                                     button5Actions,
                                     null,
                                     nextAction);
  stage.addScene("FiveButtonScene", fiveButtonScene);
  
  var button6Names = ["Dance Moms", "SYTYCD Next Gen", "Dancing with the Stars", "Lost", "Tom and Jerry", "Americas Got Talent"];
  var button6Actions = [sixButtonAction1, sixButtonAction2, sixButtonAction3, sixButtonAction4, sixButtonAction5, sixButtonAction6];
  sixButtonScene = new ButtonsScene("What show does Maddie \n judge on?",
                                     null,
                                     button6Names,
                                     button6Actions,
                                     null,
                                     nextAction);
  stage.addScene("SixButtonScene", sixButtonScene);
  

  
  labelScene = new LabelScene("Try Again!", "Better luck next time", homeAction, nextAction);
  stage.addScene("LabelScene", labelScene);
  
  endingScene = new LabelScene("Congrats!", "You have finished the quiz!", homeAction, null);
  stage.addScene("endingScene", endingScene);
  
 stage.transitionTo('OneButtonScene');
}

function draw() {
  stage.draw();
}

function homeAction(){
  stage.transitionTo('OneButtonScene');
  //    comm.pause();
}

function nextAction(){
  stage.transitionTo('OneButtonScene');
  //    comm.pause();
}

function button1Action()
{
  console.log("Button 1 pressed");
  stage.transitionTo('OneButtonDescScene');
}

function button1DescAction()
{
  console.log("button1DescAction button pressed");
  stage.transitionTo('TwoButtonScene');
}

function twoButtonAction1()
{
  console.log("YES Button pressed");
  stage.transitionTo('LabelScene');
}

function twoButtonAction2()
{
  console.log("Maybe Button pressed");
   stage.transitionTo('ThreeButtonScene');
}

function twoButtonDescAction1()
{
  console.log("2 button YES Button pressed");
  stage.transitionTo('ThreeButtonScene');
}

function twoButtonDescAction2()
{
  console.log("2 button Maybe Button pressed");
  //  stage.transitionTo('OneButtonDescScene');
}

function threeButtonAction1()
{
  console.log("3 Button YES  pressed");
  stage.transitionTo('FourButtonScene');
}

function threeButtonAction2()
{
  console.log("FourButtonScene");
   stage.transitionTo('LabelScene');
}

function threeButtonAction3()
{
  console.log("3 Button Definitely Not  pressed");
  stage.transitionTo('LabelScene');
}

function fourButtonAction1()
{
  console.log("4th Button Action pressed");
  stage.transitionTo('LabelScene');
}

function fourButtonAction2()
{ 
  console.log("4th Button Action pressed");
  stage.transitionTo('LabelScene');
}

function fourButtonAction3()
{
  console.log("4th Button Action pressed");
  stage.transitionTo('FiveButtonScene');
}

function fourButtonAction4()
{
  console.log("4th Button Action pressed");
  stage.transitionTo('LabelScene');
}

function fiveButtonAction1()
{
  console.log("5th Button Action pressed");
  stage.transitionTo('LabelScene');
}

function fiveButtonAction2()
{
  console.log("5th Button Action pressed");
  stage.transitionTo('LabelScene');
}

function fiveButtonAction3()
{
  console.log("5th Button Action pressed");
  stage.transitionTo('LabelScene');
}

function fiveButtonAction4()
{
  console.log("5th Button Action pressed");
  stage.transitionTo('LabelScene');
}

function fiveButtonAction5()
{
  console.log("5th Button Action pressed");
  stage.transitionTo('SixButtonScene');
}

function sixButtonAction1()
{
  console.log("6th Button Action pressed");
  stage.transitionTo('LabelScene');
}

function sixButtonAction2()
{
  console.log("6th Button Action pressed");
  stage.transitionTo('endingScene');
}
function sixButtonAction3()
{
  console.log("6th Button Action pressed");
  stage.transitionTo('LabelScene');
}
function sixButtonAction4()
{
  console.log("6th Button Action pressed");
  stage.transitionTo('LabelScene');
}
function sixButtonAction5()
{
  console.log("6th Button Action pressed");
  stage.transitionTo('LabelScene');
}
function sixButtonAction6()
{
  console.log("6th Button Action pressed");
  stage.transitionTo('LabelScene');
}
// all these are needed to handle touch/mouse events properly
window.touchStarted = stage.touchStarted.bind(stage);
window.touchMoved = stage.touchMoved.bind(stage);
window.touchEnded = stage.touchEnded.bind(stage);
window.mousePressed = stage.mousePressed.bind(stage);
window.mouseDragged = stage.mouseDragged.bind(stage);
window.mouseReleased = stage.mouseReleased.bind(stage);

////////////////////////////////INDEX////////////////////////////////////////////
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width">
    <meta name="viewport" content="minimum-scale=1,maximum-scale=1">

    <script type="text/javascript" src="/libs/browser-polyfill.js"></script>
    <script type="text/javascript" src="/libs/p5.js"></script>
    <script type="text/javascript" src="/libs/p5.dom.js"></script>
    <script type="text/javascript" src="/libs/manager.js"></script>
    <script type="text/javascript" src="/libs/scene.js"></script>
    <script type="text/javascript" src="/libs/scene-utils.js"></script>
    <script type="text/javascript" src="/libs/Slider.js"></script>
    <script type="text/javascript" src="/libs/ImageLabel.js"></script>
    <script type="text/javascript" src="/libs/Globals.js"></script>
    <script type="text/javascript" src="/libs/SceneSetup.js"></script>
    <script type="text/javascript" src="/libs/ConsoleOpeningScene.js"></script>
    
    <script type="text/javascript" src="sketch.js"></script>

    <link rel="stylesheet" type="text/css" href="/libs/main.css">
  </head>
  <body>
  </body>
</html>


```

to view:
[View my UI](http://localhost:8000/SceneSetup-Examples/)

*you have to set up the sever first using the CMD bar*