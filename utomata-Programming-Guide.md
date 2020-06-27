## Getting started

utomata is a Javascript library for interactive browser based cellular automata experiments. The following guide will help you get started on programming and experimenting with utomata.

#### 1. Create an html page
In order to get utomata to run in the browser we must first create a new .html file with the following text: 

```html
<!DOCTYPE html>
<html>
   <body>
   </body>
   <script src="http://soogbet.gitbub.io/utomata/utomata.js"></script>
   <script type="text/javascript">

   </script>
</html>
```

Opening this file with a modern browser (Chrome and Firefox are recommended) will simply tell it to render an empty page which has access to the utomata library. 


#### 2. Create an instance of utomata 

Inside the second (empty) script tag, add the following line: 

```js
var uto = new utomata(1024, 1024);
```
This line does three things: first, it creates a new cellular automata system and stores it in a variable called 'uto'. Second, it sets the size of that system using the two provided number parameters. In this case, 1024 columns and 1024 rows of cells. You can set any these to be any number, however please note that A. due to how graphics cards are designed - powers of two generally work better, and B. performance may vary greatly between different graphics cards. Lastly, This command inserts a new html canvas element into our page and gives it the same size as our system, so that each cell is represented by a single pixel.

#### 3. Run a transition function

Next, add the following line:

```js
uto.run("V = vec(1, 0, 0);");
```

Now that we have set up our page and our system, we can ask utomata to have each and every cell (or pixel) doing something. The run() function accepts a string parameter that can be thought of as an instruction that tells each individual cell how it should behave. Once called, This instruction will be applied to all cells in the system roughly 60 times per second. Refreshing the page with the above command inserted should result in a red rectangle 1024 by 1024 pixels. Next, let us take a closer look at how transition functions work. 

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
          mod(      // modulo(a, b) >> return the leftover from a over b
             time,  // (modulo) time
             100    // (modulo) by 100
          )         // close mod
       , 100        // divide by 100 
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




