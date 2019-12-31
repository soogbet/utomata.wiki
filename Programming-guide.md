# utomata programming guide 

##utomata.js

utomata is a lightweight, dependency free javascript framework for generalized cellular automata (CA). It uses WebGL for rendering onto the HTML canvas element, allowing browser based fast implementation of a wide range of CA algorithms at high frame rates. The framework is designed for exploration of emergent behaviours towards art and design projects, as well as for procedural content generation.

utomata uses a functional programming syntax to describe CA algorithms.

##Basic usage

```html
<!-- add a link to utomata lib -->
<script src="js/utomata.js"></script>
```

```javascript
// instantiate a system
var uto = new Utomata();

// basic setup, passing width and height as parameters
uto.setup(1024, 1024);

// run Conway's game of life
uto.run("V = add(eql(3.0, V9), mlt((eql(4.0, V9), V)))" );

```

### Initialization options

utomata may be linked with an existing canvas element by instantiating it with the canvas id: 

```javascript
// instantiate a system
var uto = new Utomata("utoCanvasId");
```

The setup function supports an optional third parameter for setting the initial configuration
```javascript
// setup with a red configuration
var config = "V = vec(1.0, 0.0, 0.0, 1.0)"
uto.setup(1024, 1024, config);
```

### Additional options

A currently running system can be stopped 
```javascript
// pause a currently running system
uto.stop();
// resume running 
uto.run();
// reset to initial configuration
uto.setup();
```
### Input

utomata accepts an optional input image. It can be used both in the configuration rule and also in the program itself. The input can be either a url string or an existing <img> DOM element
```javascript
// set input image from url
uto.setInput("http://path.to.img.png");
// set input image 
var inputImg = document.getElementById("myImage"); 
uto.setInput(inputImg);
// the image can then be used as a configuration rule
uto.setup(512, 512, "V = I");
```
utomata also has a getOutput method. This allows chaining together multiple instances. note: this is not designed for high frame rates as it uses the javascript toDataURL() function.
```javascript
utoB.setInput(utoA.getOutput());
```

