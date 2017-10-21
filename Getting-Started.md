## Creating a blank window
Now that we installed n00blib, let's test it out by creating a blank game window. To do so, you need to first create a main class.

	public class MyGame {
		public static void main(String[] args) {
			
		}
	}

Once you do that, we have to create a `Game`. First import `com.n00blib.general.Game`...

	import com.n00blib.general.Game;
	
	public class MyGame {
		public static void main(String[] args) {
			
		}
	}

Then create a `Game`.

	import com.n00blib.general.Game;
	
	public class MyGame {
		public static void main(String[] args) {
			Game game = new Game();
		}
	}

Once you have created a `Game`, you can launch it by calling `Game.launch()`.

	import com.n00blib.general.Game;
	
	public class MyGame {
		public static void main(String[] args) {
			Game game = new Game();
			game.launch();
		}
	}

Now compile your program. It should display a blank black window, if you followed all the steps correctly.