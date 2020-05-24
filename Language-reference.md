# Control Methods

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

## Setters: 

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

Example: 
```javascript
uto.setEdgeType("REPEAT");
```

### setStateDimension(dim)
Set the state dimension to be used by the system. This Method determines how utomata interprets and displays the state of cells. Each cell in the system is always four dimensional, but its display colour may be mapped in 4 different ways:  

* 1: The system will use the first member for RGBA channels; other members are ignored.
* 2: The system will use the first member for RGB channels and the second member for the alpha. Other members are ignored
* 3: The system will use the first, second and third members for RGB channels respectively and set the alpha channel value to 1.0.
* 4: The system will use the all four members for RGBA respectively.

Parameters: 
+ dim (int): a number between 1 and 4.

Example: 
```javascript
// display the system as greyscale with alpha channel using only the first and second vector members.
uto.setStateDimension(2);
```

### setFrameRate(fps) 
Set the maximum number of steps per second. Default is 60. 

Parameters: 
+ fps (int): maximum steps per second. accepts values between 1 and 60. 

Example: 
```javascript
// set the system to transition only once per second
uto.setFrameRate(1);
```

## Getters

### getOutput()
Return a reference to the system as an image. This is useful for saving, displaying or rerouting to another system.

### getInfo()
Return a formatted string containing realtime system info

### getErrors()
Return current system errors, if none returns an empty string.

### getWidth()
Return the current number of columns in the system

### getHeight()
Return the current number of rows in the system

### getEdgeType()
Return the current edge type

### getTransition()
Return the current transition function

### getConfig()
Return the current configuration vector

### getMouseX()
Return the column the mouse is currently over  

### getMouseY()
Return the row the mouse is currently over

# utomata operators:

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


