
# screen 

a screen is a single part of your application and manages all the things on screen
with a screen you can add entities 
 
### making a screen
```
screen initscreen = new screen(this, "home");
```
this just makes a defult screen with the id "home"
this refers to a window 

### adding an entitie to the screen 
```
screen.addEntity(new button(10, 10, 100, 30, initscreen, this));
```

this will add a button to the screen
### selecting a screen in a window
window class has a function called selectScreen 
you pass the name of the screen as a string and the window will then only display this screen
```
selectScreen("home");
```
