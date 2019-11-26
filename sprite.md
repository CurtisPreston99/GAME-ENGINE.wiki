a sprite is just the game engines view of a set of pictures 

if you wish to just load a single sprite

## individual sprite
```
new sprite("images/tshitup.png", window)
```
this is just a string to where the picture relative to the data folder.
window is just a reference the window object 

## sprite strip
if you want to load a sprite strip

```
new sprite("images/tshitup.png", width, window),
```
this sprite loading function takes the string of where the image is relative to data folder

width is the width that the sprite strip should be split on

you can also define hight
```
sprite(fname, w, h, win)
```
this just cuts off the rest of the image


## loading sprites from sprite sheets 

//todo
