## Basic setup

In order to get utomata to work in your html page, three things need to happen: 
1. link utomata library to your page. this is done below with the first script tag.
2. create a utomata object to work with and give it a size - how many rows and columns of cells we want it to have. This property will also determine the size and aspect ratio of the canvas which the library will insert into our page. 
3. run the instance by giving it a transition function. 

```html
<!DOCTYPE html>
<html>
   <head>
      <script src="http://soogbet.gitbub.io/utomata/utomata.js"></script>
      <script type="text/javascript">
         // create a system with one million cells
         var uto = new utomata(1024, 1024);
         
         // run the system
         uto.run(`
            // reset all cells to random binary state
            config = vec(rnd(rdm()));
         
            // run conwway's game of life
            V = add(eql(3, V9), mlt(eql(4, V9), V));
         `);
      </script>
   <head>
   <body>
   </body>
</html>
```

## run(transition)

This method accepts a string value containing the program that runs our graphics card. This is known as the transition functions, as it describes the system's transition from one state to the next. The example above sets two important utomata variables. Let's start by looking at the second one: V. 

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

## Initialization options

#### You can apply utomata to an existing canvas element by instantiating it with the canvas id: 

```javascript
var uto = new Utomata("utoCanvasId");
```

#### The setup function supports an optional third parameter for setting the initial configuration
```javascript
// setup with a red configuration
var config = "V = vec(1.0, 0.0, 0.0, 1.0)"
uto.setup(1024, 1024, config);
```

#### Basic control 

A currently running system can be stopped 
```javascript
// pause a currently running system
uto.stop();
// resume running 
uto.run();
// reset system to previous initial configuration
uto.setup();
```
#### Input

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

