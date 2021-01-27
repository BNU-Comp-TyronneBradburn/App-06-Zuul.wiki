Welcome to the App-06-Zuul wiki!

# Description (10 Marks)

In this world of Zuul you have been tasked by the King to reclaim his lost treasure, The King has sent to yo a nearby forest to look for a dungeon where the thieves have stored the treasure. However, you only a short time before the thieves come back.

This game is based on the classic console-based game Colossal Cave Adventure by Will Crowther (1975) see

    

User Requirements

You have been tasked with creating a new small version of Zuul to use as proof of concept.
For this purpose, your game should contain a minimum of 8 rooms for individual programmers, 12 rooms for a team of two and 16 rooms for a team of 3.
The game prototype must include the following new features:-

* Add a Player object with energy and a score.
* A set of items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
* A Map object that contains a set of interconnected rooms
* An increased set of recognized command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
* A clear single objective.

# Example Zuul Rooms

![](https://raw.githubusercontent.com/BNU-CO452/BlueJ-Apps/master/images/Zuul-00.jpg)

# Example of Game Requirements

Out game will consist of 12 rooms based on the classic Colossal Cave Adventure and the objective is to find the hidden treasure which is in a room that is difficult to find. Some of the rooms have items that must be used in order to progress.

**Item List**

1.  Tennis racquet
2.  The ball can't be picked up without having a tennis racquet.

# Software Design

**UML Use Case Diagram (20 Marks for 10 use cases)**

The student should add a use case diagram summarising the functionality of the game Use Case Diagram.

![](https://am3pap003files.storage.live.com/y4mqu7tZHpal807qgW7hUzR_NddgHdWQfb2XvBA1tbwcKktR34KIz8Wuu9ALw5HaSZIRs4hzmtrhvt6qWtMJvG-CEUQieKd1D_2aNM8t2vfIg6LcVUtdJ2l-iscPzmlIX2AQg4wf2xasdvknCAu6JEzLxF5TMQqQIEimJEOmzBwCWh_Zjq2Ehg1kYWnbfQblC6w?width=1226&height=714&cropmode=none)


**UML Class Diagram (20 marks for 10 classes)**

The student should replace this class diagram with a class diagram of their completed game The design must be an extension of this basic design.
Basic Design 

*The student should include a more detailed Class Diagram *

![](https://am3pap003files.storage.live.com/y4m99xNcPpEQ9JTpFFKkw1dBF7aSqCzT4x-uAhf9gnCmlT_jHtvvCm-_7Q1-JOFYd7LzDCForLVXJUFDgY06y0sO54hsp_DTPfXIbinbaMhW_pM07570tgI7JzkpocWdAUVS2cWd2GSPD_YSP5Ks8mYGm-1SAamyITxZ_9JkErfF3aQZyXeYV2qsoqWlr7bwsmR?width=1258&height=746&cropmode=none)


# Black Box Testing (40 marks for 20 Black Box Tests)

Each member of the team must produce at least 10 Black Box tests and a minimum of 20 in total

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01|north from origin|"go north" from origin|The player will go to the next room|The player goes to the next room| 
| 02|south from room|"go south" from room|The player will move back to the origin room|The player goes to the original room| 
| 03|west from origin|"go west" from origin|The player will move west|The player goes to the room that is west|
| 04|east from origin|"go west" from origin|The player will move east|The player moves to the room that is east|
| 05|pickup key|"take key"|The player takes the item|key is taken|
| 06|pickup chalice|"take chalice"|The player takes the item|chalice is taken|
| 07|pickup gold bars|"take gold bars"|The player takes the item|gold bars is taken|
| 08|pickup sword|"take sword"|The player takes the item|sword is taken|
| 09|pickup shield|"take shield|The player takes the item|shield is taken|
| 10|pickup armor|"take armor"|The player takes the item|armor is taken|
| 11|pickup bottle|"take bottle"|The player takes the item|bottle is taken|
| 12|pickup tourch|"take torch"|The player takes the item|torch is taken|
| 13|pickup coins|"take coins"|The player takes the item|coins is taken|
| 14|pickup diamond|"take diamond"|The player takes the item|diamond is taken|
| 15|pickup ruby|"take ruby"|The player takes the item|ruby is taken|
| 14|unlock a door with key|"unlock door"|the player unlocks the door and moves to the next room|The player unlocks the door and moves|
| 15|check time|"time"|the game will display the timer|the game shows the time remaining|
| 16|reach the exit|go north from coin room|the player will reach the exit and win|the player reaches the exit and wins|
| 17|run out of time|"go north" to any room|the game will display that "you ran out of time" and ends|game ends and displays "you ran out of time"|
| 18|wrong direction|"go south" from oringin|no exit message|the game will display "there is no door"
| 19|pick up with no item in room|"take item" in a room with no item|item is not avaiable|item is nor avaiable|
| 20|unlock a door without key|"go north" from corrindor|you cant unlock the door without the key|you cant unlock the key without the key|

# Game Walkthroughs (Testing 40% of total)

To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below. These walkthroughs should include

    Going into each of the rooms
    Winning the game
    Losing the game
    Picking up each item
    Using each item
    Using each command word
    Updating the player status and score

[Test 1 - Contains all the tests but winning the game](https://github.com/BNU-Comp-TyronneBradburn/App-06-Zuul/blob/main/BlueJ-App06/Test-Game%20lost.txt)

[Test 2 - Winning the Game](https://github.com/BNU-Comp-TyronneBradburn/App-06-Zuul/blob/main/BlueJ-App06/Test%202%20Winning%20the%20game)

# Programming Issues (20 marks for 10 issues)
Each member of the team must have posted at least 3 issues and a total of 10 issues.

* A win condition where the player enters the last room the game will automatically end the game
* Health that will decrease 
* Energy that will decrease will when moving to rooms
* Activating traps when the player enters the room and the player takes damage
* Checking inventory
* Adding an inventory
* Add an extra character to fight
* prints the timer when the player does an action 
* End the game when health drops to 0 
* A way to recover health   

# Application Evaluation (10 Marks for 5 improvements)

An evaluation with list of at least 5 ways the game can be improved or extended.

* Add a fight 
* Add some traps
* A way to teleport
* A way to lose Score
* A way to check Inventory 

