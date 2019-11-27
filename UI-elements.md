this engine has 3 implemented ui elements

### button
this is a simple button press and it turns true, let go and it goes back to being false
#### initializing 
```
button b=new button(x, y, width, height, scene, window)
```
#### getting value
```
b.getVal()
```
as simple as that at it will return true or false depending on its state


#### adding a hook
just extend the class and over rider the ValUpdate function with what you want to happen when the button is pressed
```
public class buttonex extends button {

	public buttonex(int x, int y, int sizex, int sizey, scene s, window w) {
		super(x, y, sizex, sizey, s, w);
		// TODO Auto-generated constructor stub
	}
	
	@Override
	public void ValUpdate(){
		//code goes here
	}

}
```



### slider
#### initializing 
```
new slider(x, y, width, height, scene, window, name);
```
this will give you values between 0 and 1
you can also define a min and max value
```
new slider(x, y, width, height,min,max, scene, window, name);
```
this will then give you values between min and max depending on the pos of the slider
#### getting value
```
s.getVal()
```
this will return a float of the current value
#### adding a hook
simply extend the slider class and override the Valupdate method
```
public class sliderx extends slider {

	public sliderx(int x, int y, int sizex, int sizey, float minVal, float maxVal, scene s, window w, String name) {
		super(x, y, sizex, sizey, minVal, maxVal, s, w, name);
	}

	public sliderx(int x, int y, int sizex, int sizey, scene s, window w, String name) {
		super(x, y, sizex, sizey, s, w, name);
	}

	@Override
	public void ValUpdate() {
		w.println("val changed");
	}
}
```
### toggle
toggle is like a button but it stays in the set value untill pressed again
#### initializing 
```
new toggle(x, y, width, height, scene, window, name)
```
#### getting value
```
toggle.getVal();
```
this will return a boolean for the state of the button
#### adding a hook
just extend the toggle class and over ride the ValUpdate method
```

public class togglex extends toggle {

	public togglex(int x, int y, int sizex, int sizey, scene s, window w, String name) {
		super(x, y, sizex, sizey, s, w, name);
	}

	@Override
	public void ValUpdate() {
		w.println("toggle value changed");
	}

}
```

### textarea 
a text area is a simple way to get text from the user 

#### initializing 
```
t=new textbox(x, y, width, height, scene, window,name)
```

#### getting value
```
t.getVal()
```
this returns a string of what the text contains.
#### adding a hook
