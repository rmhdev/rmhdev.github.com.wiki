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

http://server.com/400x400.jpg
http://server.com/100x300.png
http://server.com/500x320.gif

Advanced image creator url

http://server.com/000000/400x400.jpg : background color set to black (hexadecimal)
http://server.com/red/400x400.jpg : background color set to red (color name)
http://server.com/cccccc/000000/400x400.jpg : background color set to gray, font color set to black (hexadecimal)

