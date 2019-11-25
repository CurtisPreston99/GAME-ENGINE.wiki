
# screen 

a screen is a single part of your application and manages all the things on screen
with a screen you can add entities 
 
### making a scene
```
scene initscreen = new scene(this, "home");
```
this just makes a default screen with the id "home"
this refers to a window 

### adding an entitie to the screen 
```
scene.addEntity(new button(10, 10, 100, 30, initscreen, this),"entitiyname");
```

this will add a button to the screen
### selecting a screen in a window
window class has a function called selectScreen 
you pass the name of the screen as a string and the window will then only display this screen
```
selectScene("home");
```
