##9/6/16 
Today, I made my motion machine code into a cpp file and added in all of the other files to the code.
I also figured out how to use the git command (which is very confusing/overwhelming)
The steps: 
 cd documents -> cd StudentLogs -> git add "BirkenAllyse.txt" -> git status -> git commit -m "added text file" 
 -> 2 times -> git push
 
##9/8/16 
 Today, I made my pneumatic arm code into a cpp file and added it to my "EventProject.comm" file. 
 This way, I can call each action instead of using the void loop later on. 
 This(hopefully)works also for the motion machine code.
 We cant really test it right now because there isn't an easy way to find the AMIB's serial numbers
(without disassembling the mechanism). 

##9/9/16
Today, I filled out my student progress report thing for my binder.
 It took me a lot longer than expected.
I also experimented with all of the UI stuff given to us today.  
It seems to be more intuitive than programming we did before. 

##9/12/16
Today, I learned how to make Arduinos communicate with hardware. 
I also worked on learning more UI stuff.
I started to make my own custom UI stuff.
My computer also had major issues with git command.
*Shout out to Mr. Stewart for fixing it*

##9/13/16
Today, I helped Jennifer learn how to use git CMD.
I taught her how to push her student log to gitHub.
We ran into a couple errors but Ixchel helped us "push" through (no pun intended). 
I also tried to work on my UI but my computer was throwing error after error and I am very frustrated:(

##9/15/16
Today, I did my performance review and it went well.
I also was taught what each of the UI lines of code means.
It all makes sense now and I am currently creating a quiz based off my dance moms knowledge.:)

##9/16/16
Today I attempted to finish my UI about Dance moms.
I am currently trying to make an "end" scene.
I thought that I added everything I needed but it doesn't work and I don't know why. 
It's not going so well... Per usual.
But I will figure it out! Hopefully soon!

##9/19/16
Today, I realized that there is a difference between ```ButtonScene``` and ```LabelScene```. 
It seems stupid but ButtonScene is for buttons and a LabelScene doesn't have buttons. 
Life makes sense.
```javascript
 endingScene = new LabelScene("Congrats!", "You have finished the quiz!", homeAction, null);
 stage.addScene("endingScene", endingScene);
```
I also finished my UI quiz about Dance Moms!

![](http://i.imgur.com/9Yc9USU.png)

![](http://i.imgur.com/iBGIBz8.png)

##9/20/16
Today, I helped Sophia and Jennifer with creating their wiki pages.
I also completed my binder in preparation for the check tomorrow.
I had a meeting with my counselor so I missed the entire period(aka didn't get to work) 

##9/22/16
Today, I began creating my UI for the hardware.
I also sorted all of my programming files into the correct folder.

##9/23/16
In first period, we made videos of people taking our custom UI quizzes. 
I also finished my UI with the HW for the Motion Machine.

![](http://i.imgur.com/SiCDD1n.png)


##9/26/16
Today, I began creating UI for the pneumatic arm. 
In first period, I *broke* everything. *yayyy*
I fixed it in 4th period!

##9/27/16
Today, I tried adding an admin button and everything broke part 1,000,000.
And it's really hot.
It's a *great* day.

##9/28/16
Today, we didn't have group therapy...```rip``` 
I also fixed the admin button issue. 
The admin button now appears on all scenes.
The password for the admin button is 2016.

![](http://i.imgur.com/nHxHzxK.png)

##9/29/16
Today, I put the info button on the scenes that needed it.
I've been getting the same error over and over again.
Shout out to Kenny for fixing it.
The BCSketch stuff needed to be in front of the admin stuff.

![](http://i.imgur.com/DdR6FDm.png)

```javascript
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
```
I also created a play or demo scene for the motion machine.
Now I have to create one for the pneumatic arm.

##9/30/16
Today, I added a play or demo scene for the pneumatic arm.
I also switched some transitions because I thought I needed to.
But that broke my program so I have to fix it.
In 4th, I fixed it.
I also added a slider to my motion machine UI and it works with my hardware. 
