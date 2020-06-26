## Getting started

#### 1. Create an html page
Utomata is a javascript library that can be linked to any HTML page. In order to use it you need to first create a new .html file with the following: 

```html
<!DOCTYPE html>
<html>
   <body>
   </body>
   <script src="http://soogbet.gitbub.io/utomata/utomata.js"></script>
   <script type="text/javascript">
      /* your script goes here */
   </script>
</html>
```

#### 2. Create an instance of utomata 

Inside the second script tag, add the following line: 

```js
var uto = new utomata(1024, 1024);
```
This creates a new system and inserts a canvas element into our html page to draw to. The two number parameters are the width and height of our new system, so that it would, in this case, consist of 1024 columns and 1024 rows of cells. They can be any number, but due to the nature of graphics hardware - powers of two work faster. The upper limit naturally varies greatly between different graphics cards.


#### 3. Run a transition function

Next, add the following line:

```js
uto.run("V = vec(1, 0, 0);");
```

The run() function kicks the system into action. It expects a statement in the form of a string (surrounded by single or double quotes) that tell each cell in the system what to do at each new step (which is roughly 60 times per second). Cells in utomata can be thought of as pixels whose state is any (RGB) colour at any given time step. these colors are represented in utomata as a vector containing one, two, three or four numbers between 0 and 1. The expression _vec(1, 0, 0)_ thus represents a colour with a full red value, no green and no blue. So in this algorithm, every cell, signified by the variable _V_ are uniformly assigned a red colour. our page should now contain a red square - 1024 * pixels in size.
  


## Transition function

As described above, the transition function is an instruction that is applied to each and every cell in the system. It is named this way because it describes a transition from one cell state to another. There are countless possible transition functions for cells in 2D grid. Let's divide them into the following classes: 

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




