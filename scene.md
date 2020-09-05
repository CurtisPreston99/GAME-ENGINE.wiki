
# screen 

a screen is a single part of your application and manages all the things on screen
with a screen you can add entities 
 
### making a scene
```Java
scene initscreen = new scene(this, "home");
```
this just makes a default screen with the id "home"
this refers to a window 

### adding an entity to the screen 
```Java
scene.addEntity(new button(10, 10, 100, 30, initscreen, this),"entitiyname");
```

this will add a button to the screen
### selecting a screen in a window
window class has a function called selectScreen 
you pass the name of the screen as a string and the window will then only display this screen
```Java
selectScene("home");
```

### custom scene class
this is the preferred way of making scenes makes creating the scene's  

```Java
public class CustomScene extends scene {

    public CustomScene(window Parrent, String id) {
        super(Parrent, id);
        //you can add entitys to the scene here rather than in the parent class

    }

    @Override //this function gets called every frame the scene is selected this allows for the pre-draw setup 
    public void tick() {
      //you can also check entity states in here as well 
    }

}

```