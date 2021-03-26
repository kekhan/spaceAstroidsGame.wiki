Welcome to the spaceAstroidsGame wiki!
## How to build a Game with JavaScript and Html5
### Creating a game canvas 
Part 1 - Getting Started
> 
This guide demonstrates Html5 canvas. 
Html5 Canvas is used for visualizations for the web. Canvas allows users to create stunning graphics on the web. Html5 Canvas is used for games. Web-developed games can be used without downloading. One advantage of creating games on the web is computer memory.  
> 
### Requirements
1. Html5
2. javaScript
3. Chrome browser
> 
### Setup
1. HTML5 File
> 
The html5 setup will have the <canvas> tag and the <script> elements. The <canvas> tag designates an area in the web page for graphics and images. Javascript code is written inside the <script> element. For our project, you will write the javascript code in a separate js file. Let’s Start!

* Create a file called index.html.
* Inside the index.html file, write HTML skeleton code
* Go to the body tag  and  inside the body tag, write the following two lines of HTML code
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




