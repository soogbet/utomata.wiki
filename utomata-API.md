
## Utomata(width, height)

The constructor creates a new instance of utomata and inserts a canvas element in to the body tag of the DOM. 

```js
var uto = new Utomata(1024, 1024);
```

## run(transition) 

The run method attaches a transition function to all cells and instructs them to start performing it (up to) 60 steps per second.
```js
uto.run("V = vec(1,0,0);");
```

## stop() 

The stop method pauses a currently running system. it can be resumed be calling run() with no parameters.

## config(rule)

## setVar(key, value)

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
