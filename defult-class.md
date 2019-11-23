
this is the set up of your main class in this GE

`

public class mainWindow extends window{
	public static void main(String[] args) {
		window.main("engine.helper.mainWindow",args); // run the class
	}

	@Override
	public void settings() {
		size(800,800);//screen size
		screen initscreen = new screen(this, "home"); //init screen
		addScreen(initscreen); // adding screen to the window
		selectScreen("home");  // selecting the screen 
		initscreen.addEntity(new button(10,10,100,30,this)); //adding a button to the screen
	}

	@Override
	public void setup() {
		// TODO Auto-generated method stub

	}

	@Override
	public void update() {
		//this method is run every frame
	}

	@Override
	public void keyUpdate() {
		//this method is called  whenever a keyboard update happens pressed or realized use input to check 
	}

	@Override
	public void mouseClick() {
		//this method is called when a mouse button press happens
	}
}

`