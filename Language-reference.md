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


