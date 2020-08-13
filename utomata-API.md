
## Utomata(width, height)

The constructor creates a new instance of utomata and inserts a canvas element in to the body tag of the DOM. 

```js
var uto = new Utomata(1024, 1024);
```

## run(transition) 

The run() method accepts a transition function (in string format). The transition function is then applied to each cell in the system at each time step. 

The following line runs the system and tells each cell to take on a red color at each time step.
```js
uto.run("V = vec(1,0,0);");
```

## stop() 

The stop method pauses a currently running system. The system can later be resumed be calling run() with no parameters.

```js
uto.stop();
```

## setUniform(key, value)

utomata can accept external variables. These are known as uniforms because their value is the same for all cells. This mechanism is useful for controlling the behaviour of a system using external input such as GUIs, physical sensors, live external data etc. Variables are entered as key-value pairs, and once entered can be used inside the transition function. Changing a value for an existing key is the same as inserting it. 

```HTML
<input type="range" min="0" max="1.0"  step="0.01" value=".5" onchange="uto.setVar('redValue', this.value)" >
```

```js
// set initial value
uto.setVar('redValue', 0.5);
// run the system
uto.run("V = vec(redValue,0,0);");
```

## edge(type)

## fps(n)

## size(width, height)

## input(img)

utomata accepts an optional input image. It can be used both in the configuration rule and also in the program itself. The input can be either a url string or an existing <img> DOM element

```js
// set input image from url
uto.input(document.getElementById("myImg"));
```

## zoom(mag)

## seed(n)

## getFps()

## getVars()

## getParams()

## getErrors()
