# Game Design

The game achieved the following features: 

1. [Game code independent from Android](#game-code-independent-from-android)

2. [Adaptive with screen size](#two)

3. [Complex Extensions](#three)

4. [Extensibility](#four)


## 1. Game code independent from Android
<div id="one"><div>
The game have implemented with a greate structure that used `Factory` and `Observer` design pattern. 

Game have two part. Android part and Java part, the [Java part](#one_one) is independent from [Android part](#one_two). The game code will be separated from the environment. The game code will be packed and used on other platforms that uses Java. Hence the game code will be implemented with observer design pattern. Hence the game code will contain a set of interfaces that will be implemented when the game code is being used.


### 1.1 Java Part
<div id="one_one"><div>
Java part defined a set of interfaces that needed to be implemented by the android part and passes objects to the Java part through the FroggerGame class. 

#### The interfaces include:
	1. DBManager
	2. SoundControl
	3. FrogCanvas

These interfaces insured the Frogger package does not depend on any android package. For example, instead of directly drawing on the canvas provided by the android view, the implementation used a canvas of Bitmap, and did not change a line of code in the Java part.


### 1.2 Android Part
<div id="one_two"><div>
The Android part of code contains a WelcomeActivity, an GameActivity and GameView. The Android part of code also contain three classes including: 

	1. RankDatabaseHelper
	2. Sounds
	3. UsingCanvas

These classes provide the utility that required by the Java part. And the GameView also need to passes the height and width of the screen to the FroggerGame class.


## 2. Adaptive with screen size
<div id="two"><div>
The game will be able to adjust the sizes and layout according to the screen size. This is achieved by the GameSetting class, which will carry the game information and assets including screen width and height. All the drawing part in the screen, it will adjust their size and position according these two numbers. 


## 3. Complex Extensions
<div id="three"><div>
The game have the following extensions:

- Animations when the sprites move around
- A highest score table that persists
- Sound effects
- Multiplayer
- Levels
- Stars that can add scores


# 4. Extensibility
<div id="four"><div>

The game have great extensibility in `two` ways. 

Firstly, the game can easily add `new scene`. The game is implemented with the concept of scene. Every page in the game is a scene, and all the scene is being managed by FroggerGame class, the scenes will be jumbed automatically with the scene id(a String) returned with its onTouch method. Too add a new Scene, all modification required is add one line of the id and class to the FroggerGame, which will generate a new object via a `Factory` class `SceneFactory`.

Secondly, the core game code is also implemented with create extensibility. For example, every Car or Log in the game are being managed by a `Lane`, which will extent a ArrayList of ActiveItem, which are implemented by Car and Log. The Lane do not care which kind of item its managing, it only perform what it need to do, and it will get new items from its ItemManager, which will be implemented by Cars and Logs, and they will generate new Car or new Log to the Lane. This part of code adopted the `Observer` design pattern.
























































 