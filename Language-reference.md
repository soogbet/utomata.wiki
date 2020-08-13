# utomata Language Reference

Cells in a utomata system have a continuous, normalized 4D state. under the hood, they are calculated as GLSL fragment shaders, but utomata uses a higher level functional syntax for expressing the transition function applied to each cell.
All operators are able to mix vector dimensions in order to increase the range of valid programs. Of course, program validity does not ensure that the program produces useful, or even remotely coherent results; most possible programs emphatically do not. 

The return value for all operators is always a 4 dimensional vector, however, the actual output of the system - how it translates a 4D state into colour, depends on the global stateDimension setting listed above. 

## Value operators 

### V
The current value of the cell on which the transition function is being applied to. 

### V0, V1, V2, ..., V32
Preset totalistic neighbourhoods. the number indicates how many cells are summed 
TODO: create graphic here. 

### vec(a, b, c, d)
Return a vector value. This operator accepts 1,2,3 or 4 float values but always returns a 4D vector
vec(a) >> vec4(a, a, a ,a);
vec(a, b) >> vec4(a, a, a ,b);
vec(a, b, c) >> vec4(a, b, c, 1.0);
vec(a, b, c, d) >> vec4(a, b, c, d);


### val(a, b)
Retrieve the current value of the cell at column a and row b

### rdm()
Return a random float value between 0 and 1. 

### Binary operators

#### add(a, b) 
#### sub(a, b) 
#### mlt(a, b)
#### div(a, b)
#### pow(a, b)
#### mod(a, b)
#### stp(a, b)
#### eql(a, b)
#### cil(a, b)
#### flr(a, b)
#### rnd(a, b)
#### min(a, b)
#### max(a, b)
#### dot(a, b)
#### dst(a, b)

### Unary operators
#### sqt(a)
#### log(a)
#### sgn(a)
#### frc(a)
#### nrm(a)
#### sin(a)
#### cos(a)
#### tan(a)
#### asn(a)
#### acs(a)
#### atn(a)


# Programming API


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

## config(value)

It is often desirable to configure a system to a particular initial state. The default state of cells in utomata is 0, that is, the 3D vector vec(0,0,0). however, the config function accepts a string statement that overrides this initial state by accepting a different vector. It is important to note that while this statement can make use of any and all utomata functions, it cannot use the V values or U() function because cells have no value at the time of configuration. It is however possible (and quite useful) to use the cell.x and cell.y values within a config statement in order to a varied initial state. The same goes for the rdm() function which returns a pseudorandom number.

Calling config() without parameters resets the system to its currently defined configuration.

```js
// configure to a white initial state:
uto.config("vec(1)");

// configure to a random binary state with a 50/50 split
uto.config("stp(rdm(), 0.5)");

// map R and G values to cell X and Y values over the entire system
uto.config(vec(cell.x, cell.y, 0);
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

## fps(n)

The fps() method determines the framerate of utomata - that is - how many steps-per-second the system runs. Values between 0 (none) and 60 are accepted. Note that the actual framerate depends greatly on the width and height of the system and on your graphics card. setting the framerate to 60 means that utomata will TRY to render at 60 fps, but the actual rate is likely to be less than that. 

```js
// run utomata at 12 steps per second
uto.fps(12);
```

## edge(type)

utomata has two ways of treating the neighbourhoods of cells that are at the edges of the system (i.e. the first row, which has no cells above it). "CLAMP" means that whenever a cell at the edge looks-up a neghibour that isn't there - the result will be 0. "REPEAT" means that the look-up will wrap around the other side of the system so that, for instance, the cell directly ABOVE the cell at (0,0) is the cell at (0,1). Note that calling edge will reset the system to its configuration.

```js
// set utomata to use REPEAT.
uto.edge("REPEAT");
```

## size(width, height)

It is possible to manually resize an existing system without calling the constructor. Note that calling size will reset the system to its configuration.

```js
// resize the system 
uto.size(256, 256);
```

## input(img)

utomata accepts an optional input image. It can be used both in the configuration rule and also in the program itself using the I value and I() function. the input must be a reference to an HTML <img> element.

```js
// set input image from url
uto.input(document.getElementById("myImg"));
```

## zoom(mag)

By default, a utomata system is viewed at 1:1, so that each cell is occupied by a single pixel. This can be changed by setting the zoom to a higher number. 

```js
// set magnification to 16 times larger
uto.zoom(16);
```

## seed(n)

Utomata uses an internal, simple pseudorandom number generator. The seed value can be set for getting deterministic results from the rdm() function. 

```js
// set random seed
uto.seed(4.2342562);
```

## errors()
Return array of current system errors, if no errors exist it returns an empty array.

## getUniforms()
Return an object containing the key-value pairs for all uniforms defined on the system.

## getOutput()
Return a reference to the system as an image. This is useful for saving, displaying or rerouting to another system.

## getInfo()
Return a formatted string containing realtime system info

## getWidth()
Return the current number of columns in the system

## getHeight()
Return the current number of rows in the system

## getEdgeType()
Return the current edge type

## getTransition()
Return the current transition function

## getConfig()
Return the current configuration vector

## getMouseX()
Return the column the mouse is currently over  

## getMouseY()
Return the row the mouse is currently over

