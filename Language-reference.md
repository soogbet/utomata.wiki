## Methods

### setup( width, height, config )
Setup a new system. After a call to setup has been made, subsequent calls without parameters reset to configuration state. 

Parameters: 
+ width (float): The number of columns in the system 
+ height (float): The number of rows in the system
+ config (vec): A static vector to initialize each cell

Example: 
```javascript
uto.setup(256, 256, "vec(1.0, 0, 0)" );
```

### run( transition )
Run a system with a transition function string parameter. if null or it the transition rule is invalid - the system will run the last valid system if passed or the null transition: "V=V;"

### stop() 
Pause a currently running system. The stop method does not reset the system to configuration

### setInput( img ) 
Set the input to the system. accepts either a string url for an image or an existing image DOM object 

### setEdgeType( type )
Set the edge type for the system. accepts either "REPEAT" or "CLAMP" string parameters. 
note: "REPEAT" only works for systems with a power-of-two width and height. Otherwise utomata will revert to "CLAMP"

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


