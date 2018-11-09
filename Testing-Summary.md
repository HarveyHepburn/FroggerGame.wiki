# Testing Summary

## Unit Testing

The game contain six JUnit test classes contain 22 test methods that tested the most classes in the game. There are 11 of the test methods are black box tests and another 11 is white box testing. The tests class including:

	ClassicFroggerSceneTest
	ItemsTest
	LaneTest
	FroggerGameTest
	GameSettingTest

They covered most of the methods that have important usages for the game. In the testing, we discovered many problems that being fixed after being detected. Because our game implementation is very complex, which have 56 classes/interfaces, hence it requires a lot of objects to run certain methods or class. To do that, we created new objects that required by the class that being tested. In this way, we have accomplished to cover more codes.


## integration  Testing

Our integration contains the signup, login, choose different levels, sound system, playing the game and appropriate reminder at the reasonable situation. 
*  while testing the signup and login, we followed test cases: 
	1.  login without signing up. 
	2.  signup without logging in. 
	3.  signup by using the wrong input and check the reminder.
	4.  check whether the jump between different activities is right.
*  while testing the choosing levels, we followed test cases: 
	1.  check whether the jump between different activities is right.
	2.  check the animation of choosing different levels.
*  while testing the playing in different levels, we followed test cases: 
	1.  check whether the jump and reminders between different activities is right, for example, whether it will remind the collision and successfully accomplished the game.
	2.  check whether the timer works well.
	3.  check whether stars appeared randomly and eating can bring the timer added.
	4.  check whether logs and cars appeared randomly.
	5.  check whether these items moved out of the bound.
	6.  check the background music and the jump music.
	7.  check the animation while frog moving 
We did these tests through all of the different situations and test them as a whole each time.






