Welcome to the spaceAstroidsGame wiki!
## How to build a Game with JavaScript and Html5
### Creating a game canvas 
Part 1 - Getting Started
> 
This guide demonstrates how to use html5 canvas to create games. You will learn to build a space shooter game using javascript, css and html5. 
Html5 Canvas is used for visualizations for the web. Canvas allows users to create stunning graphics on the web. Html5 Canvas is used for games. Web-developed games can be used without downloading.

### Requirements
1. Html5
2. javaScript
3. Chrome browser
> 
### Setup
1. HTML5 File Setup
> 
The html5 setup will have the <canvas> tag and the <script> elements. The <canvas> tag designates an area in the web page for graphics and images. Javascript code is written inside the <script> element. For our project, you will write the javascript code in a separate js file. Let’s Start!

* Create a file called index.html.
* Inside the index.html file, write HTML skeleton code
* Go to the body tag  and  inside the body tag, write the following two lines of HTML code:
> 
`<!DOCTYPE html>`

`<html>`

`<head>`
 
`<title>Space Astroids</title>`

`</head>`

`<body onload ="startGame()">`

`<canvas id="canvas">`

`</canvas>`

`<audio id="music"></audio>`

`</body>`

`</html>`

* The <script> element has an attribute called src. The path of the Javascript file is assigned to src.

> > `<script type="text/javascript" src="spaceAstroids.js"></script>`

### Create Game Object
In this section you will learn about creating a movable player. The game object will be the main player. 
1. Create a rectangle.
The game object is a class that has the width property, height property, x, y and more.
* Create a class called GameObject.

* Class GameObject(x,y,width,height){

* The class has multiple method which are listed in the following list:

> Draw - Draws the game object to the canvas element.

> Move - The game object moves based on key press.

> Update - Updates the location of the game object.

> Bounds - Detects the collision of the game object.

* Use following code to update and draw the game object.





