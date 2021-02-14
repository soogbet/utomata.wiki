
# UTOMATA
<i>utomata</i> is a javascript/webGL framework for interactive, browser based [Cellular Automata](https://en.wikipedia.org/wiki/Cellular_automaton) experiments. It is designed for exploration of emergent virtual structures in computational art and design, modelling, simulation and procedural content generation.

<!-- Examples collection on codepen -->
<!-- other links ? -->
<!-- a touchdesigner COMP implementation -->
[utomata.net](https://utomata.net)

### Table of Contents

1. #### [Basic Usage](#basic)
1. #### [Introduction](#intro)
1. #### [Programming Guide](#guide)
    * [Creating an HTML page](#create)
    * [Instantiating Utomata](#instance)
    * [Applying a transition function](#trans)
    * [Accessing Neighbours](#neighbour)
    * [Applying a configuration](#conig)
1. #### [Case studies](#examples)
    * Elementary Automata
    * Game of Life
    * Abelian Sandpile
    * Reaction Diffusion
1. #### [API](#api)
    * Methods
    * Getters
    * Setters
1. #### [Language Reference](#ref)
    * Data types
    * Variables
    * Neighbourhoods
    * Unary Operators
    * Binary Operators
    * Misc

## Basic usage <a name="basic"></a>

```html
<!DOCTYPE html>
<html>
   <body></body>
   <script src="utomata.js"></script>
   <script>
      // create a system
      var uto = new  utomata(512, 512);
      // configure to random binary: 10% white
      uto.setup("vec( stp(random(), 0.1))");
      // run Conway's game of life
      uto.run("add(eql(3, V9), mlt(eql(4, V9), V))");
   </script>
</html>
```

# Introduction <a name="intro"></a>

[Cellular Automata](https://en.wikipedia.org/wiki/Cellular_automaton) (CA) is a family of algorithms featuring discrete entities (cells) that continuously interact with one another. Typically, they are organised in a fixed, two dimensional, regular grid. At regular intervals, all cells simultaneously transition from their current state to a new state, while consulting the states of their neighbours. This is called the *transition function*. Cell state may take any form, however, numerical data is most commonly used. As each cell in the system performs this transition, it both affects and is affected by its neighbours over time, causing a feedback loop from which complex, higher-order structures may emerge.
There are countless possible transition functions, almost all of which quickly drive the system towards either a uniform, static global state or to utter noise. However, there are also (countless still) functions that result in the emergence of coherent structures that posses interesting,  beautiful and potentially even useful patterns of behaviour. Many of which have already been discovered in the 70+ years of CA research. Most will never be.

Utomata is framework for exploration of CA algorithms. It is designated for trans-disciplinary research in computer science, art, design, education or any combination of the above. It uses WebGL to calculate CA transition functions, allowing hardware accelerated implementations to run in the browser. It is light weight, dependency free and easy to embed in any web page. Utomata's minimalist functional syntax can express any algorithm up to outer-totalistic 4D continuous state systems or equivalent.


# Programming Guide <a name="guide"></a>

#### 1. Creating an HTML page <a name="create"></a>

Utomata is Javascript library that can work in any HTML page. To get started, create a new text file with the following text:

```html
<!DOCTYPE html>
<html>
   <body>
   </body>
   <script src="http://soogbet.gitbub.io/utomata/utomata.js"></script>
</html>
```
Saving this file with a .html extension and opening it with a modern Desktop browser (Preferably Chrome or Firefox) will tell it to render an empty page which accesses the utomata library directly from this repository.

#### 2. Instantiating utomata <a name="instance"></a>

Add the following script tag after the first script:

```HTML
<script type="text/javascript">
  var uto = new utomata(256, 256);
</script>
```
This second script creates a new instance of utomata and stores it in a variable called *uto*. Our new system consists of 256 rows and 256 columns of cells (65,536 cells in total), and is now ready for work. A utomata system can be set to any size, however, powers of two (2, 4, 16, 32, ...) are generally better performant and very large systems (4K+) require dedicated graphics hardware in order to run smoothly.  

#### 3. Applying a transition function <a name="trans"></a>

Now that we have set up our page and our system, we may ask utomata to have all of its cells do something at regular intervals. Add the following line to the second script tag:

```js
uto.run("vec(1, 0, 0, 1)");
```
The run() method accepts a transition rule that is applied to every cell in the system, (up to) 60 times per-second (fps). It is important to note that this rule is not a javascript function but a string containing instructions in a special syntax that runs on our graphics card. This is what allows utomata to calculate large systems at high frame rates.

The above transition rule is a constant 3D vector. Utomata uses vectors to describe cell states as RGBA color. As such, each component in this vector conforms to its corresponding color component. Applying it as the transition function means that at each time step (also called a frame), each and every cell will adopt these 4 numbers as its new state - 1 for red, 0 for green, 0 for blue, and 1 for alpha (transparency), resulting in a static uniformly red system.

```js
uto.run("vec(1, 0.5 ,1)");
```
Utomata state vectors are normalized, that is, they are capped to numbers between zero and one. If the 4th vector component is not provided, alpha is assumed to 1.0 - fully opaque. The above rule tells all cells to have full Red, half green and full blue, resulting in pink. This notation can express any color that our screen can display.

```js
uto.run("vec(cell.x, cell.y, 0)");
```
Uniform systems are ones in which all cells have the same color. This, of course, is the simplest possible transition rule, of which there are exactly 256^4 unique variations - all possible values of 32bit float color. The above rule uses the X and Y position of each cell to affect its red and green color respectively. Note that cell positions are also normalized such that the top left cell is at (0,0) and the bottom right cell is at (1, 1).

```js
uto.run("vec(random())");
```
Static systems are also quite simple, as cell states never actually change over time. Running the above transition function will result in *white noise*, running at 60 fps. The random() function returns a normalized floating point number that each cell then adopts as its new state. Providing only a single number to a vector sets it to all four vector components, resulting in greyscale color.

Below is a collection of simple transition functions to play around with:

```GLSL
// calculate the distance from the cursor
vec(dst(cell.xy, cursor.xy))
```
```GLSL
// create horizontal waves using the sine function and the time-step variable
vec(sin(time*0.05 + cell.x*20)*0.5 + 0.5)
```

```GLSL
// explore perlin noise using the mouse
vec( noise(cell.xy*2 + cursor.xy*100) )
```

#### Notes:
on random and noise in GLSL


#### 4. Accessing neighbours <a name="neighbour"></a>

Introduction

##### Totalistic
V1 to V9

##### Outer-Totalistic
U() function

Creating a custom neighbourhood

N-body system


#### 5. Applying a Configuration <a name="config"></a>


### Case Studies <a name="examples"></a>


#### Elementary Automata 


#### Game of Life

One of the most widely known CA's is The Game of Life.

```GLSL
add(eql(3, V9), mlt(eql(4, V9), V))
```

Let's separate it into its components:

```GLSL
add(                  // add up the following two operations
    eql(3, V9),       // return 1 if the Moore Neighbourhood (inclusive) is equal to 3, otherwise 0
    mlt(              // multiply the following two operations
	eql(4, V9),   // return 1 if the Moore Neighbourhood (inclusive) is equal to 4, otherwise 0
	V             // return the value of the cell in question
    )                 // end multiply
)                     // end add
```


#### Reaction Diffusion
