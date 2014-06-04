This writeup assumes that you have already completed the [Setup Git](https://github.com/MissionBit/mobile-game-dev/wiki/Day-1:-Setup-Git) section and have a working development environment.

***
### Clone, import and install

You'll be creating a doodlejump clone called Megajumper, and the starter code is provided for you. Clone the repository https://github.com/MissionBit/megajumper into your projects folder. Import the project into Android Studio, and run it on your phone. You should see the Mission Bit logo on the screen that doesn't interact with anything. Pretty boring.

Just as before, the majority of the code for this game is located in the `core` directory. Open core/src/com.missionbit.megajumper/MegaJumper.java in Android Studio. Right now, there isn't much code in here, but all the basic functions have been created for you. The lifecycle of the game looks like this:
*  when you first open the app, the `create()` function is called, which loads the image you need, determines the dimensions of the screen, and calls `resetGame()`.
  *  right now `resetGame()` is empty, but it will soon hold all the code you need to reset the state of the game (randomizing the platform locations, setting the score to 0, etc)
*  when the game is running, the `render()` function will be called repeatedly. The render function clears the screen, and then calls `updateGame()` and `drawGame()`.
  * `updateGame()` is also left empty (which is why this game is so boring right now), but it will hold all the code that keeps track of game rules (gravity, accumulating points, checking for wins/losses, etc).
  * `drawGame()` is where all the graphics code for your game will go. All of your graphics calls should lie between the `batch.begin();` and `batch.end();` lines - this ensures that all the drawing happens at once, which is important to make your game performant. Note that the coordinates that `batch.draw` uses to position images may not be what you're used to in other graphics programming. The coordinate (0, 0) is located at the bottom left of your screen and values increase going up and right.

***
### Adding physics
Now let's take this game and add some interactivity to it - when you tap the screen, the image (lets call it a player from now on) should jump up and then fall back down. In order to do this, we will need to 1) process touchscreen events, 2) keep track of the position and velocity of the player, and 3) use some physics to make the movement realistic. Thankfully libGDX makes these tasks pretty painless!

First, for the sake of clarity, rename all occurrences of the `img` variable to `playerImage` so you know what it is you're dealing with.

`Gdx.input.justTouched()` will return a boolean value that tells you whether the screen is being touched or not. Since we want to use this information to influence the player's location, the code that checks for touches should go in the `updateGame()` function. Similarly, the position and velocity of the player are governed by physical rules, so this code should also go in the `updateGame()` function.

Let's first start by keeping track of the position and velocity of the player. We can use the `Vector2` object provided by libGDX to keep track of coordinate pairs (x and y position, and x and y velocity respectively). Add the following properties, or instance variables to your code above the `create()` function definition:
```java
private Vector2 playerPosition;
private Vector2 playerVelocity;
``` 
These 2 lines state that playerPosition and playerVelocity are both variables which can hold `Vector2` objects (recall that Java is picky when it comes to types, so you have to specify exactly what type each variable is when you declare it). The `private` keyword will come into play later.

You declared those 2 variables, but you still need to assign values to them. Add the following code above the call to `resetGame()` in the `create()` function, which will create the `Vector2` objects.
```java
playerPosition = new Vector2();
playerVelocity = new Vector2();
```

When the `Vector2` objects are created, they assign the x and y values to 0 by default. This isn't what you want for the initial position and velocity of the player so you will have to change that. Since the initial position and velocity of the player must be set every time the game is reset, the following code should go inside the `resetGame()` function:
```java
playerPosition.set(width/2, 0);
playerVelocity.set(0, 0);
```
This will start the player off at the bottom center of the screen with no velocity. Now add a `Vector2` object called `gravity` in the same way that you added `playerPosition` and `playerVelocity`, and set it to (0, -20) in `resetGame()`.

Its important that you have the following line at the top of your `updateGame()` function:
```java
float deltaTime = Gdx.graphics.getDeltaTime();
````
This gives you the amount of time (in seconds) that has elapsed since the last call to `render()`. This is useful because libGDX (and your phone) make no guarantees that the `render()` function will be called in uniform time intervals. In order to make your game operate smoothly, you want to use the `deltaTime` to determine how big of a change to make since the last frame.

Finally, in `updateGame()`, you will have to take care of all the business logic that makes this all work.
The general idea is to check for a touchscreen tap - if there is a tap, then you want to change the y component of `playerVelocity`. If not, then do nothing. In either case, you also have to factor in the effects of gravity on the velocity and position of the player. You can use the following code to handle the touchscreen events:
```java
if (Gdx.input.justTouched()) {
  playerVelocity.y = 500; //you'll have to experiment with this number
}
```
and another chunk of code (underneath the touchscreen code) to handle gravity. If you remember your physics, you can give this a shot on your own but if you don't here's something to get you started:
```java
playerVelocity.add(gravity); //the force of gravity will make the player decelerate
playerPosition.mulAdd(playerVelocity, deltaTime); //use the player's current velocity and the time elapsed to determine the player's new position
```

Finally, you need to make some changes to `drawGame()` so that it draws the image at the position dictated by `playerPosition` instead of (0, 0). The touchscreen code shows how you can access the x and y values of a `Vector2` object, so use the same notation to get those values here.

If you did everything correctly, you should have a game that shows the player at the bottom of the screen for a split second before it falls due to the gravity that you just added. Repeated taps on the touch screen should bring the player back into view using the same kind of motions as in Flappy Bird. In fact, the code you have right now could also be used to build that too!

***
### Adding a platform
3 add a platform (rectangle)

***
### Reorganizing the code
4 refactor into classes (player and platform)

***
### Adding multiple platforms
5 add multiple platforms at different heights

***

6 add accelerometer control

***

7 add scrolling (camera)

***

8 add scoring (fonts)

***

9 add a menu and win/lose (game states)

***

10 make it your own