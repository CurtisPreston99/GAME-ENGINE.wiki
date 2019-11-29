everything that appears on the screen is an entity, the entity class itself is an abstract class

when making an entity you have 4 methods to write

| method | description |
|-----|----|
| update | this method is called every dick of your game and should describe what is happening to the entity|
|draw|this is called when rendering the entity you are given a reference to the frames Pgraphics object you are to draw to this canvas|
|click|this method is called every time the |
|key|this method is called every time a key is pressed|

an example player object that moves around the screen with wasd
```
package game;

import engine.scene;
import engine.window;
import engine.entity.entity;
import engine.sprite.sprite;
import engine.sprite.spriteGroup;
import processing.core.PGraphics;

public class player extends entity {
	sprite sprite;

	public player(int x, int y, int size, scene s, window w) {
		super(x, y, size, s, w, "player");
	}

	@Override
	public void update(window w) {
		int speed = 1;

		if (w.input.get("shift")) { //if shift is pressed  go faster 
			speed = 10;
		}
		if (w.input.get('W')) {
			y = y - speed;
		}
		if (w.input.get('S')) {
			y = y + speed;
		}
		if (w.input.get('A')) {
			x = x - speed;
		}
		if (w.input.get('D')) {
			x = x + speed;
		}
	}

	@Override
	public void draw(PGraphics b) {
		b.rect(x, y, sizex, sizey);
	}
	@Override
	public void click() {
	}
	@Override
	public void key() {
	}
}
```