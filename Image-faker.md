Web service to create images dinamically.

## Requirements

* Must be accesible from any browser.
* The image will be created with characteristics defined in the url.
* Image formats: JPG, PNG and GIF.
* The size of the image should be written in the image (400x400).
* Some predefined sizes should be called (like pal, ntsc, etc.).
* With usage stats (optional).

## Resources

* [Dummy image](http://dummyimage.com/): made with PHP. With source code.

## Basic proposal

**Home page**

Brief description of all the possibilities to create images using the parameters in the url.

**Default image creator url**

* `http://localhost/400x400.jpg`
  * Image size: 400x400
  * Format: jpg
* `http://localhost/100x300.png`
  * Image size: 100x300
  * Format: png
* `http://localhost/500x320.gif`
  * Image size: 500x320
  * Format: gif

**Advanced image creator url**

* `http://localhost/000000/400x400.jpg` : 
  * background color set to black (hexadecimal)
  * Image size: 400x400
  * Format: jpg
* `http://localhost/red/400x400.png` : 
  * background color set to red (color name)
  * Image size: 400x400
  * Format: png
* `http://localhost/cccccc/black/400x400.jpg` : 
  * background color set to gray (hexadecimal)
  * font color set to black (color name)
  * Image size: 400x400
  * Format: jpg

**Personalized text**

* `http://localhost/400x400.jpg?text=Hello+world`
  * Image size: 400x400
  * Format: jpg
  * Text: "Hello world"
* `http://localhost/white/blue/400x400.gif?text=Donostia+San+Sebastiàn+Vesterålen`
  * Background color set to white (color name)
  * Font color set to blue (color name)
  * Image size: 400x400
  * Format: gif
  * Text: "Donostia San Sebastiàn Vesterålen"

**Predefined images**

* `http://localhost/ntsc.png`
  * Background color set to default
  * Font color set to default
  * Image size: 720x480
  * Format: png
* `http://localhost/yellow/pal.gif`
  * Background color set to default
  * Font color set to default
  * Image size: 768x576
  * Format: gif

## Infrastructure

* `Silex`, for the controller
  * http://silex.sensiolabs.org/
* `Imagine`, for image creation/manipulation
  * http://imagine.readthedocs.org/
