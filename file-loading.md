this game engine has a buffer implemented if you wish to use this use a loader object, an instance is made with every window

#loading files

## loading a plain text file
```
loader.loadTxt(String fname)
```
this will load a text file then add it to the buffer

## loading json objects
```
loader.loadJSON(String fname)
```

this returns a JSON object from the processing library

[json object reference](https://processing.org/reference/JSONObject.html)

## loading xml

```
loader.loadXML(String fname)
```
this returns a XML object form the processing libary

[XML object reference](https://processing.org/reference/XML.html)


## loading an Image
```
loader.loadImage(String fname)
```

this returns a PImage

[PImage reference](https://processing.org/reference/PImage.html)

# saving files
//todo

