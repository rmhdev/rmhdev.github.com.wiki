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
* `http://localhost/100x300.png`
* `http://localhost/500x320.gif`

Advanced image creator url

* `http://localhost/000000/400x400.jpg` : 
  * background color set to black (hexadecimal)
  * Image size: 400x400
* `http://localhost/red/400x400.jpg` : background color set to red (color name)
* `http://localhost/cccccc/000000/400x400.jpg` : background color set to gray, font color set to black (hexadecimal)
