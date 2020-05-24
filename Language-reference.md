## Methods

### setup( width, height, config )
Setup a new system. After a call to setup has been made, subsequent calls without parameters reset to configuration state. width and height may be any integer value but powers of two are faster.

Parameters: 
+ width (float): The number of columns in the system  
+ height (float): The number of rows in the system
+ config (String): A static vector to initialize each cell

Example: 
```javascript
 // create a new system with 256 columns by 256 rows and an initial configuration of all red cells
uto.setup(256, 256, "vec(1.0, 0, 0)" );

// reset the system to initial configuration
uto.setup();
```

### run( transition )
Apply and run a transition function on a previously setup system. if no transition is provided and none previously set, the identity rule will be applied: "V=V".

Parameters: 
+ Transition (String): A utomata statement.  

Example: 
```javascript
// run Conway's Game of Life
uto.run("V = add(eql(3.0, V9), mlt((eql(4.0, V9), V)))" );

// resume running a paused system
uto.run();
```

### stop() 
Pause a currently running system. The stop method does not reset the system and can be overriden with run().

Example: 
```javascript
uto.stop();
```

### setInput( img ) 
Set the configuration of the system as an image.

Parameters: 
+ image (reference to an image or an image url): 

Example: 
```javascript
var myImg = document.getElementById("#config01");
uto.setInput(myImg);
```

### setEdgeType( type )
Set the edge type for the system. Edge type determines the neighbourhood topology of the system. REPEAT sets the system as toroidal, so that cells at the edges include the opposite edge within their neighbourhood. REPEAT only works for systems whose width and height are powers of two - Otherwise CLAMP will be used.

Parameters: 
+ type (String): "CLAMP" or "REPEAT"


### setStateDimension(dim)
Set the state dimension to be used by the system. This determines how the system uses vector values to apply the transition function. 
* 1: The system will use the red channel for all values including the alpha. other channels are ignored
* 2: The system will use the red channel for the first three values (rgb) and the green channel the alpha value. Other channels are ignored
* 3: The system will use the red, green and blue channels respectively and set the alpha channel value to 1.0.
* 4: The system will use the red, green, blue and alpha channels respectively.

### setFrameRate(fps) 
Set the maximum number of steps per second. Default is 60. 

### getOutput()
### getInfo()
### getErrors()
### getWidth()
### getHeight()
### getEdgeType()
### getConfigRule()
### getMouseX()
### getMouseY()


## operators 

utomata uses a functional syntax to describe transition functions of up to 4D state continuous state cellular automata.  Under the hood, utomata operators are wrappers to common GLSL functions, along with some syntactic sugar so regular GLSL fragment code should work just as well. 

utomata is designed towards automatic and non-analytical programming paradigms so, unlike in GLSL, all operators accept mix vector dimensions in order to maximize the range of valid programs. Of course, program validity does not ensure that the program produces useful, or even remotely coherent results; most possible programs emphatically do not. 

The return value for all programs is always a 4 dimensional vector, however, the actual output of the system depends on the global stateDimension setting. 

### Value operators 
#### vec(a, b, c, d)
#### val(a, b)
#### random()

### Binary operators
#### add(a, b) 
#### sub(a, b) 
#### mlt(a, b)
#### div(a, b)
#### pw (a, b)
#### md (a, b)
#### stp(a, b)
#### eql(a, b)
#### cil(a, b)
#### flr(a, b)
#### rnd(a, b)
#### mn (a, b)
#### mx (a, b)
#### dt (a, b)
#### dst(a, b)

### Unary operators
#### sqt(a)
#### lg (a)
#### sgn(a)
#### frc(a)
#### nrm(a)
#### sn (a)
#### cs (a)
#### tn (a)
#### asn (a)
#### acs (a)
#### atn (a)


