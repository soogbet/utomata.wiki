
# utomata
<i>utomata</i> is a javascript/webGL framework for interactive, browser based [Cellular Automata](https://en.wikipedia.org/wiki/Cellular_automaton) experiments. It is designed for exploration of emergent virtual structures in computational art and design, modelling, simulation and procedural content generation.

[utomata.net](https://utomata.net)

*This project is in early stages of development. Please contact me for enquiries.*

1. [Basic Usage](#basic)
1. [Introduction](#intro)
1. [Programming Guide](#guide)
1. [API](#api)
1. [Language Reference](#ref)


## Basic usage

```html
<!DOCTYPE html>
<html>
   <body></body>
   <script src="utomata.js"></script>
   <script>
      // create a system
      var uto = utomata(512, 512);
      // configure to random binary: 10% white
      uto.config("vec( stp(random(), 0.1))");
      // run Conway's game of life
      uto.run("add(eql(3, V9), mlt(eql(4, V9), V))");
   </script>
</html>
```


# Introduction <a name="intro"></a>

[Cellular Automata](https://en.wikipedia.org/wiki/Cellular_automaton) (CA) is a family of algorithms featuring discrete entities (cells) who interact with one another. Typically, they are organised in a fixed, two dimensional, regular grid. At regular intervals, each cell transitions from its current state to a new state, while consulting the states of its neighbouring cells. This is called the transition function. Cell state may take any form, however, numerical data is most commonly used, and in particular binary data, that is, either zero or one. As each cell in the system performs this transition, it both affects and is affected by its neighbours over time, causing a feedback loop from which complex, higher-order structures may emerge.
There are countless possible transition functions. Almost all of which would quickly drive the system towards either a uniform, static global state or to utter noise. However, there must also be (countless still) functions that are capable of supporting the emergence of coherent, organic, interesting and potentially useful patterns of behaviour. Many of which have already been discovered in the 70+ years of CA research. Most will never be.


## Main Features:
* Hardware accelerated
* light weight, dependency free and easy to embed in any web page
* Interactive, hackable and live-coding ready
* Allowing variable neighbourhoods
* Use of high dimensional continuous state vectors
* Features a functional syntax, capable of describing a wide range of computational models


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
