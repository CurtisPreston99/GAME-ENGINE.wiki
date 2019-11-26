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

the saving fucking is using function overloading
## saving plaintext
```
Loader.save(String text,String fname)
```
this will save the text to a file called fname in the data folder

## saving JSON objects
```
Loader.save(JSONObject jsonobj,String fname)
```
this just saves the object as plaintext in the data folder

## saving xml
```
Loader.save(XML xml,String fname)
```
saves xml as plain text in data folder