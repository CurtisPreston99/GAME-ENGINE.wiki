# sprite groups

a sprite group is multiple sprites that makeup 1 "larger" sprite 
for example, you may have a player character but have all the different parts of the character be there own sprite so a sprite for legs torso ect

this allows for those grouping to be made easily 

## defining in code
```
 new spriteGroup(sprites,pos,  spd, width, height, w);
```
spites is an array of sprites 
pos is an array of int[2] 1 per sprite this defines where the subsprite is on the larger group
spd is an array of ints 1 per sprite also this just the rate of the sprite speed the larger this number the slower 1=next sprite frame every frame,2 = every second frame ect

## using json

you can also use json to load your sprite groups

### loading
```
spriteGroup.JSONload(w.Loader.loadJSON("grouptest"),w);
```
this loads the file grouptest and sends the json object to the loadjson static method in the spriteGroup class this loads all of the sprites and puts them into a spriteGroup for you

## JSON formatting

the json formatting is fairly straight fowrd
here is the grouptest file
```
{
"width":64,
"height":64,
"sprites":[
    {"sprite":"images/spriteGroupTest/bodyUP.png",
    "cutX":64,
    "X":0,
    "Y":0,
    "spd":4}
]
}
```
this defines width and height
then the sprites atrabute has a json array of all the infomation needed for each sprite
this is then parsed and a groupSprite is then made