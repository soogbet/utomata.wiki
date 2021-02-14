# Utomata Wiki

1. [Introduction](#intro) <br>
1. [Programming Guide](#guide)<br>
1. [API](#api)<br>
1. [Language Reference](#ref)<br>

# Introduction <a name="intro"></a>

[Cellular Automata](https://en.wikipedia.org/wiki/Cellular_automaton) (CA) is a family of algorithms featuring discrete entities (cells) who interact with one another. Typically, they are organised in a fixed, two dimensional, regular grid. At regular intervals, each cell transitions from its current state to a new state, while consulting the states of its neighbouring cells. This is called the transition function. Cell state may take any form, however, numerical data is most commonly used, and in particular binary data, that is, either zero or one. As each cell in the system performs this transition, it both affects and is affected by its neighbours over time, causing a feedback loop from which complex, higher-order structures may emerge.
There are countless possible transition functions. Almost all of which would quickly drive the system towards either a uniform, static global state or to utter noise. However, there must also be (countless still) functions that are capable of supporting the emergence of coherent, organic, interesting and potentially useful patterns of behaviour. Many of which have already been discovered in the 70+ years of CA research. Most will never be.

<i>Utomata</i> is a javascript/webGL framework for interactive, browser based Cellular Automata experiments. It is designed for exploration of emergent virtual structures in computational art and design, modelling, simulation and procedural content generation. The following document offers a comprehensive description of utomata and its design philosophy, a programming guide and language reference.

***

# Programming Guide <a name="guide"></a>

#### 1. Create an HTML page

Utomata is Javascript library that can work in any HTML page. To get started, create a new text file with the following text:

```html
<!DOCTYPE html>
<html>
   <body>
   </body>
   <script src="http://soogbet.gitbub.io/utomata/utomata.js"></script>
</html>
```
Saving this file with a .html extension and opening it with a modern browser (Preferably Chrome or Firefox) will tell it to render an empty page which accesses the utomata library directly from this repository.

#### 2. Instantiate utomata

Add the following script tag after the first script:

```HTML
<script type="text/javascript">
  var uto = new utomata(256, 256);
</script>
```
This second script creates a new instance of utomata and stores it in a variable called <b>uto<b>. Our new system will now contain 256 rows and 256 columns of cells (just over 65K cells in total), and is now ready for work.

#### 3. Run a transition function

Now that we have set up our page and our system, we may ask utomata to have each cell do something at regular intervals. Add the following line to the second script tag:

```js
uto.run("vec(1, 0, 0, 1)");
```
The run() method accepts a transition rule that is applied to every cell in the system, up to 60 times per-second. It is important to note that this is not a javascript function but a string containing instructions in a special syntax that runs on our graphics card. This is what allows utomata to calculate very large systems at high frame rates.

The above transition rule is a 3D vector. Utomata uses vectors to describe cell states as RGBA color. As such, each component in this vector conforms to a color component. Applying it as the transition function means that at each interval (or frame), each cell will adopt these 4 numbers as its new state - 1 for red, 0 for green and blue, and 1 for transparency, resulting in a static uniformly red system.

```js
uto.run("vec(1, 0.5 ,1)");
```
Utomata state vectors are normalized, that is, they can only be numbers between zero and one. If the 4th vector component is not expressed, it is assumed to be equal to 1. The above rule tells all cells to have full Red, half green and full blue color. This system is an elegant way to describe every possible color that our screens can express.

```js
uto.run("vec(cell.x, cell.y, 0)");
```
Uniform systems are ones in which all cells have the same color. This of course is the simplest possible transition, of which there are exactly 256^4 unique values. The above rule uses the X and Y position of each cell to affect its red and green color respectively. note that cell positions are also normalized so that the top left cell is at (0,0) and the bottom right cell is at (1, 1).

```js
uto.run("vec(random())");
```
Static systems are also relatively simple, as they never change between time steps. Running the above transition function will result in a white noise that changes 60 times every second as each cell picks a random state. The random() function returns a normalized floating point number. providing a single number to a vector sets it to all 4 vector components, resulting in only greyscale color.


## Transition functions

In Cellular automata cells will always retain their position and can actually do nothing more than change their state at discrete time intervals (steps). Many well known CA algorithms, such as Conway's game of Life, feature binary state: where each cell may be either black or white (0 or 1). Other algorithms feature discrete states: for example cells in the Abelian sandpile model have 4 possible states (1,2,3 or 4). utomata features a 4D continuous normalised vector state: a set of four numbers [r,g,b,a], where each number is a fraction between 0 and 1 (inclusive). For example: [ 1.0, 0.5, 0, 0.23423 ]. Performing calculations on vectors may seem intimidating at first, but this is what gives utomata its enormous expressive capacity. A 4D normalised vector can express any possible RGBA colour, allowing utomata to, at least in theory, express any possible image sequence.


```GLSL
V = vec(1,0,0);
```
The transition function is an instruction applied to each cell at each time step. The above transition function assigns a vector value into the built in variable **V** - the **Value** of the cell. This will cause all cells to constantly adopt a constant vector as their value. This vector is composed of 3 numbers: 1, 0 and 0. Assigned as its state, these will represent Red, Green and Blue respectively. Thus the value of all cells should constatnly consist of full red, no green and no blue. Note: calling vec() with only 3 numbers still returns a 4D vector whose 4th component is 1.0.

The transition function is called that because it describes the _transition_ of a cell from its current state to its next. In the above example, there appears to be no transition. However, this is because all values are constantly being set to the same constant vector. It can be thought of as the simplest possible transition function and we will refer to it as the _uniform transition_, in which all cells uniformly apply the same instruction. Let us consider some additional pieces of information which a transition function may use:

* cell coordinate
* mouse position and state (pressed or not)
* current time step
* system size
* random number
* values of other cells


```GLSL
V = vec(mouse.x, mouse.y, 0);
```
Use the mouse position to control cell values (mouse is a 2D normalised vector representing the mouse position over the grid)

```GLSL
V = vec(cell.x, cell.y, 0);
```
Use the coordinate of the cell as a differentiator (cell x and y represent the position of each cell from top left [0,0] to bottom right [1,1]);


```GLSL
V = vec(rdm());
```
assign a random normalised number to each cell. Note: providing vec() with just one number assigns it to all 4 vector components.

```GLSL
V = vec(div(mod(time, 100), 100));
```
This is a slightly more compound instruction. Let us take a closer look at it:

```GLSL
V = vec(            // vec(a) return a 4D vector (a,a,a,a)
       div(         // divide(a,b) >> a over b
          mod(      // modulo(a, b) >> return the remainder of a over b
             time,  //   a: time (current step)
             100    //   b: 100
          ),        // close mod
          100       // divide by 100
       )            // close div
    );              // close vec
```

## system classifications

* uniform: the transition function accepts no parameters. resulting in a constant uniform value for all cells.
* null-neighbourhood: The transition function accepts the cell's (x,y) position and current time step as parameters. This allows cells to have unique values and change over time. This is useful for drawing fractals, procedural textures and distance fields.
* totalistic neighbourhood: The transition function also accepts the sum of values of the cell's surrounding cells. (see also: Neighbourhood)
* outer-totalistic: The transition function has access to the values of particular cells other than the cell in question. This can be anything from one more cell to looping over every single cell in the system. (see also: U(x,y) )



## Conway's game of Life:

function above is a functional description of Conway's game of Life. Let's separate it into its components:

```javascript
add(                  // add up the following two operations
    eql(3, V9),       // return 1 if the Moore Neighbourhood (inclusive) is equal to 3, otherwise 0
    mlt(              // multiply the following two operations
	eql(4, V9),   // return 1 if the Moore Neighbourhood (inclusive) is equal to 4, otherwise 0
	V             // return the value of the cell in question
    )                 // end multiply
)                     // end add
```








***

# API <a name="api"></a>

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

## config(value = null)

It is often desirable to configure a system to a particular initial state. The default state of cells in utomata is 0, that is, the 3D vector vec(0,0,0). however, the config function accepts a string statement that overrides this initial state by accepting a different vector. It is important to note that while this statement can make use of any and all utomata functions, it cannot use the V values or U() function because cells have no value at the time of configuration. It is however possible (and quite useful) to use the cell.x and cell.y values within a config statement in order to a varied initial state. The same goes for the rdm() function which returns a pseudorandom number.

Calling config() without parameters resets the system to its currently defined configuration.

```js
// configure to a previously defined config function
uto.config();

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



***

# Language Reference <a name="ref"></a>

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
