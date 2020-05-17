# utomata Programming Guide

The following section provides a brief introduction to utomata - a javascript framework for cellular automata experiments. 


## Basic usage

Start by 

```html
<!DOCTYPE html>
<html>
	<head>
		<script src="http://labofbabel.org/utomata/utomata.js"></script>
		<script type="text/javascript">
			var uto = new Utomata();
			uto.setup(1024, 1024);
			uto.run("V = add(eql(3.0, V9), mlt((eql(4.0, V9), V)))" );
		</script>
	<head>
	<body>

	</body>
</html>
```

### Initialization options

utomata may be linked with an existing canvas element by instantiating it with the canvas id: 

```javascript
// instantiate a system
var uto = new Utomata("utoCanvasId");
```

The setup function supports an optional third parameter for setting the initial configuration
```javascript
// setup with a red configuration
var config = "V = vec(1.0, 0.0, 0.0, 1.0)"
uto.setup(1024, 1024, config);
```

### Additional options

A currently running system can be stopped 
```javascript
// pause a currently running system
uto.stop();
// resume running 
uto.run();
// reset to initial configuration
uto.setup();
```
### Input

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

