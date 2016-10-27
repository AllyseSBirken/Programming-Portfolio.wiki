##Sketch.js of 1st UI with Hardware

```javascript
'use strict'; //This causes it to be executed in "strict" mode which prevents some unsafe syntax

// Set up a new stage
var floor = Math.floor;
var stage = new Stage();

// manager variables
var manager;

//Declaring each scene
var ConsoleOpeningScene, MachinePanel, ArmPanel, ConsoleInstructionScene, GameScene, AdminSketch, BCSketch, AdminButton, MotionPlayOrDemoScene, Speedometer;
var attrs;

var logo, infoImg, MotionMachine, PneumaticArm; // Image to be used for info button

// This function would preload any images used by p5
function preload() {
	logo = loadImage("/libs/images/sphere.png");
	infoImg = loadImage("/libs/images/infoButton.png");
	MotionMachine = loadImage("/libs/images/MotionMachine.png");
	PneumaticArm = loadImage("/libs/images/arm.png");
}

// This is one of the first functions that gets called when you load the interface
// It is the function that should initialize any variables you want to access from any scene
// and it should construct the scenes in the next heirarchy level down (Such as menu scenes and custom control scenes)
function setup() {
  MASTER = true; // for two player mode, not necessary
  resizeCanvas(windowWidth, windowHeight);
  initMenuVariables();
  attrs = {fill:255, size:100, align:CENTER, style:BOLD, leading:50, strokeWeight:10, strokeColor:0}; //Text attributes variables
  
  ConsoleOpeningScene = new ConsoleOpeningScene(startButtonAction);
  stage.addScene("ConsoleOpeningScene", ConsoleOpeningScene);
  // function ButtonsScene(title, subtitle, buttonNames, buttonActions, homeButtonAction, nextButtonAction, buttonType, textAttrs){}
  //Old Code
  //this.ConsoleOpeningScene = new ButtonsScene("Machine Game", "I'D LIKE TO PLAY THE GAME", menuButtonNames, menuButtonActions, null, null, null, {size:100, leading:50});
  //stage.addScene("ConsoleOpeningScene", this.ConsoleOpeningScene);
  
  //This is the code for the Console Instruction Scene 
  ConsoleInstructionScene = new ConsoleInstructionScene(continueInstructionAction);
  stage.addScene('ConsoleInstructionScene', ConsoleInstructionScene);
  
  //This is calling the opening scene that was already created and bringing it into my UI
  ConsoleOpeningScene.addActor(new AdminButton(adminAction));
  stage.addScene("ConsoleOpeningScene", ConsoleOpeningScene);
  //AdminButton = new AdminButton(adminAction);
  //ConsoleOpeningScene.addActor(AdminButton);
  this.gameButtonNames = ["Motion Machine", "Pneumatic Arm"];
  this.gameButtonActions = [this.MotionMachineButtonAction.bind(this), this.PneumaticArmButtonAction.bind(this)];
  
  //This is necessary because BCSketch is called in the admin button library. 
  BCSketch = new BCSketch ();
  stage.addScene("BCSketch", BCSketch);
  
  //This is creating the AdminSketch that is later used to make the admin button. 
  AdminSketch = new AdminSketch(manager, stage, BCSketch, this.gameButtonNames, this.gameButtonActions);
  
  var ButtonNames = ["Motion Machine", "Pneumatic Arm"];
  var ButtonImages = [MotionMachine, PneumaticArm];
  var ButtonActions = [this. MotionPlayOrDemoSceneAction.bind(this),this.PneumaticPlayOrDemoSceneAction.bind(this)];
  // Buttonscene is part of a custom library
  // function ButtonsScene(title, subtitle, buttonNames, buttonActions, homeButtonAction, nextButtonAction, buttonType, textAttrs){}
  //this.GameScene = new ButtonsScene("Which Game Do You Want To Play?", null, ButtonNames, ButtonActions, homeAction, null, null, {size:50, leading:50});
 // stage.addScene("GameScene", this.GameScene); 
  //GameScene.addActor(new AdminButton(adminAction));
  
  
   GameScene = new ImageButtonsScene("Which Game Do You Want To Play?", 
                                  null,
                                  ButtonNames,
                                  ButtonImages,
                                  ButtonActions,
                                  'rectOutline',
                                  function() {stage.transitionTo('ConsoleOpeningScene');},
                                  null,
                                  null,
                                  null,
                                  {size:50, leading:50});
  GameScene.addActor(new AdminButton(adminAction));
  stage.addScene("GameScene", GameScene);
  
  //This calls the finished action so when the demo is done, the loading screen disappears
  manager.setEventHandler(MOTIONMACHINE.tablet.events.finishedAction, this.finishedAction.bind(this));
  manager.setEventHandler(PNEUMATICARM.tablet.events.finishedAction, this.finishedAction.bind(this));
  
  // This block creates a scene that lets the player select if they want to play the game or watch a demo
  var MMButtonNames = ["Play", "Demo"];
  var MMButtonActions = [this.MotionMachineButtonAction.bind(this),this.MotionMachineDemoAction.bind(this)];
  this.MotionPlayOrDemoScene = new ButtonsScene("Motion Machine", null, MMButtonNames, MMButtonActions, secondHomeAction, null, null, {size:100, leading:50});
  stage.addScene("MotionPlayOrDemoScene", this.MotionPlayOrDemoScene); 
  MotionPlayOrDemoScene.addActor(new AdminButton(adminAction));
  
  var PAButtonNames = ["Play", "Demo"];
  var PAButtonActions = [this.PneumaticArmButtonAction.bind(this),this.PneumaticArmDemoAction.bind(this)];
  this.PneumaticPlayOrDemoScene = new ButtonsScene("Pneumatic Arm", null, PAButtonNames, PAButtonActions, secondHomeAction, null, null, {size:100, leading:50});
  stage.addScene("PneumaticPlayOrDemoScene", this.PneumaticPlayOrDemoScene); 
  PneumaticPlayOrDemoScene.addActor(new AdminButton(adminAction));
  
  
 //Here we add an additional scene named "Machine Panel"
  MachinePanel = new MachinePanel();
  stage.addScene("MachinePanel", MachinePanel);

  
  //Here we add an additional scene named "Arm Panel"
  ArmPanel = new ArmPanel();
  stage.addScene("ArmPanel", ArmPanel);
  
  //Here we add an additional scene names "AdminSketch"
  stage.addScene('AdminSketch', AdminSketch);
   
  //Finally we transition to our menu scene once everything has been created
  stage.transitionTo('ConsoleOpeningScene'); 
  
 
}
  
  ///////////////////////////////////////////////////////////////////////////////////////
  
  


//Required draw function. Dont change
function draw() {
  stage.draw();
}

////////////////////////////////////////////////// BUTTONS ////////////////////////////////////
function adminAction() {
  manager.changeState(STATE_IDLE);
  stage.transitionTo('AdminKeyPadScene');
  console.log("admin button");
}

// This starting scene has one buttons: A start button
function startButtonAction() {
	stage.transitionTo('ConsoleInstructionScene'); // Switch to next scene --> "Console Instruction Scene"
	manager.changeState(STATE_MOTIONMACHINE); // change state to MotionMachine
}

// Defines the home button for all other scenes
function homeAction() {
  try { 
    stage.getScene(stage.activeSceneName).resetScene(); 
  } catch(e) {
    console.log("no reset function");
  }
  stage.transitionTo('ConsoleOpeningScene');
}
//This transitions the second home button to the second home page
function secondHomeAction() {
  try { 
    stage.getScene(stage.activeSceneName).resetScene(); 
  } catch(e) {
    console.log("no reset function");
  }
  stage.transitionTo('GameScene');
}
//These blocks do the transitions between scenes 
function continueInstructionAction() {
  stage.transitionTo('GameScene');
  console.log('called instruction scene action');
}
function MotionPlayOrDemoSceneAction() {
  stage.transitionTo('MotionPlayOrDemoScene');
  console.log('called play/demo scene');
}
function PneumaticPlayOrDemoSceneAction() {
 stage.transitionTo('PneumaticPlayOrDemoScene');
  console.log('called play/demo scene');
}
function PneumaticArmButtonAction() {
  stage.transitionTo('ArmPanel');
  console.log('transition to ArmPanel');
}
function MotionMachineButtonAction() {
  stage.transitionTo('MachinePanel');
  console.log('transition to MachinePanel');
}
function MotionMachineDemoAction() {
	console.log('run demo');
	stage.pause("Demo Running");
	MOTIONMACHINE.master.events.demo();
}
function PneumaticArmDemoAction() {
	console.log('run demo');
	stage.pause("Demo Running");
	PNEUMATICARM.master.events.demo();
}
function finishedAction() {
  stage.resume();
}

//All these are needed to handle touch/mouse events properly
window.touchStarted = stage.touchStarted.bind(stage);
window.touchMoved = stage.touchMoved.bind(stage);
window.touchEnded = stage.touchEnded.bind(stage);
window.mousePressed = stage.mousePressed.bind(stage);
window.mouseDragged = stage.mouseDragged.bind(stage);
window.mouseReleased = stage.mouseReleased.bind(stage);
```

##Machine Panel Code for 1st UI

```javascript
"use strict"; //This causes it to be executed in "strict" mode which prevents some unsafe syntax

function MachinePanel() {
	
  /////////////////////////////// BASIC SETUP ///////////////////////////////
	
  Scene.call(this); //Necessary for all custom scenes calls the default Scene constructor
  
  attrs = {size:25, leading:25}; //Redefining the size of text for smaller text fields
  
  //Setting maximum variables
  this.maxDistance = 200;
  
  //Creating the colorful "Mondrian" border and adding it to the scene
  this.bgBorder = new BackgroundBorder();
  this.addActor(this.bgBorder);
  
  //Creating and adding the HomeButton and giving it the homeAction defined in sketch.js
  this.homeButton = new HomeButton(homeAction);
  this.addActor(this.homeButton);
  
  //Creating and adding the title text
  this.title = new Label(windowWidth/2, windowHeight*0.16, "Motion Machine Control Panel", {size:60, leading:50});
  this.addActor(this.title);
  
  //var AdminButton;
  this.AdminButton = new AdminButton(adminAction);
  this.addActor(this.AdminButton);
  //this.addActor(new AdminButton(adminAction));
  
   this.infoButton = new InfoButton(this.infoButtonAction.bind(this));
   this.addActor(this.infoButton);
  
  /////////////////////////////// BUTTONS /////////////////////////////////
  
  // Create custom buttons to add to scene using "Textbutton" constructor
  // function TextButton(x pos, y pos, width, height, bgColor, text, textattrs, action, shape, nudge) {
  
  this.stairsOn = new TextButton(
                  windowWidth*0.2 - 100, // x position
									windowHeight*0.3 - 50, // y position
									100, // width of button
									100, // height of button
									"teal", // color of button
									"Stairs-On", // text on button
									attrs, // text attributes
									this.ActionStairsOn.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.stairsOn); // Adds button "actor" to the scene
  
   this.gateUp = new TextButton(
                  windowWidth*0.5 - 150,
									windowHeight*0.3 - 50,
									200,
									100,
									BLUE,
									"Gate-Up",
									attrs,
									this.ActionGateUp.bind(this),
									'rect'); 
  this.addActor(this.gateUp);
  
  this.CartUp = new TextButton(
                  windowWidth*0.8 - 100,
									windowHeight*0.3 - 50,
									100,
									100,
									"aquamarine",
									"Cart-Up",
									attrs,
									this.ActionCartUp.bind(this),
									'rect'); 
  this.addActor(this.CartUp);
  
  this.stairsOff = new TextButton(
                  windowWidth*0.2 - 100,
									windowHeight*0.5 - 50,
									100,
									100,
									"aqua",
									"Stairs-Off",
									attrs,
									this.StairsOffAction.bind(this),
									'rect'); 
  this.addActor(this.stairsOff); 
  
    this.gateDown = new TextButton(
                  windowWidth*0.5 - 150,
									windowHeight*0.5 - 50,
									200,
									100,
									YELLOW,
									"Gate-Down",
									attrs,
									this.ActionGateDown.bind(this),
									'rect'); 
  this.addActor(this.gateDown);
  
  this.CartDown = new TextButton(
                  windowWidth*0.8 - 100,
									windowHeight*0.5 - 50,
									100,
									100,
									"green",
									"Cart-Down",
									attrs,
									this.ActionCartDown.bind(this),
									'rect'); 
  this.addActor(this.CartDown);
  
  // Creates custom slider buttons
  // function Slider(x pos, y pos, width, min value of slider, max value of slider, default value where the button starts, action) {
  var fixedSliderSize = windowWidth*0.5; 
  this.fixedPositionSlider =  new Slider(
                           windowWidth*0.15, // x position
                           windowHeight*0.73, // y position
                           fixedSliderSize, // size of slider
                           0, // min value of slider
                           200, // max value of slider
                           0, // default value of slider
                            this.fixedChangePosition.bind(this)); // action to call on slider change
  this.fixedPositionSlider.sliderImage(logo); // "sliderImage" sets the image of the knob of the slider object
  this.addActor(this.fixedPositionSlider); // adds slider to scene

  // Label adds text to a scene
  // function Label(x pos, y pos, text, textattrs, width, height) 
  this.fixedSlideLabel = new Label(
                       windowWidth*0.4, // x position
                       windowHeight*0.63, // y position
                       "Position\n\n\n0mm                                         200mm", // text
                       {size: windowWidth*0.03, leading: windowHeight*0.09}); // text attributes
  this.addActor(this.fixedSlideLabel); // adds text to scene
}

_inherits(MachinePanel, Scene); // NECESSARY, DO NOT FORGET - PUT AT END OF CONSTRUCTOR

///////////////////////////////// BUTTON SUB FUNCTIONS //////////////////////////////////


// Turns on stairs
MachinePanel.prototype.ActionStairsOn = function() {
  console.log("Stairs-On");
  MOTIONMACHINE.master.events.stepsOn();
}

// Turns on Gate/Makes the gate move up
MachinePanel.prototype.ActionGateUp = function() {
  console.log("Gate-Up");
  MOTIONMACHINE.master.events.openGate();
}
// Turns on Cart/makes the cart move up
MachinePanel.prototype.ActionCartUp = function() {
  console.log("Cart-Up");
  MOTIONMACHINE.master.events.moveUp();
}
// Turns off Stairs
MachinePanel.prototype.StairsOffAction = function() {
  console.log("Stairs-Off");
  MOTIONMACHINE.master.events.stepsOff();
}
// Turns off Gate/makes the gate move down
MachinePanel.prototype.ActionGateDown = function() {
  console.log("Gate-Down");
  MOTIONMACHINE.master.events.closeGate();
}
// Turns off Cart
MachinePanel.prototype.ActionCartDown = function() {
  console.log("Cart-Down");
  MOTIONMACHINE.master.events.findHome();
 
}

//This creates the information button.
//The info button, when clicked, displays the instructions on how to play the game. 
MachinePanel.prototype.infoButtonAction = function(){
  console.log("info button clicked");
  this.infoButton.disable();
  var infoText ="Move the ball throughout the track";
  this.infoPopup = new InfoButtonAction(infoText, this.infoAction.bind(this));
  this.infoPopup.z = 10;
  this.infoButtonSym = this.addActor(this.infoPopup);
 }
 
  MachinePanel.prototype.infoAction = function() {
    this.removeActor(this.infoButtonSym);
    this.infoButtonSym = null;
    console.log("info button disappear");
    this.infoButton.enable();
 }
 
 //This creates/adds in the slider
 //The slider will change the stepper position values. 
MachinePanel.prototype.fixedChangePosition = function(slidePosition) {
  console.log("Curret value of Fslider is " + slidePosition);
  manager.change(MOTIONMACHINE.master.values.stepperPosition, slidePosition);
  //console.log("Curret value of the variable is " + PERPETUALBALLEVENTTT.master.values.railPosition);
  
}

```
