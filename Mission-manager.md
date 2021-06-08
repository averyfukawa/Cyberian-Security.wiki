# Functionality
The mission manager is a system used to add missions to the emailinbox and keep count on completed missions.  
Missions are internally called cases

## adding missions
Adding new missions is possible by assigning their listing and website to the typewriter game object.


## Mission difficulty
Missions have a difficulty up to level 5. Inside the emailbox there is an algorithm in place to have the following amount of missions based on a difficulty
2 missions based on 1 difficulty below the current player level
1 mission based the current player level.
2 missions based on 1 difficulty above the player level

#fact check this on tuesday
example:   
player level is 2 which means the inbox has the following missions
1 of difficulty 1
2 of difficulty 2
1 of difficulty 3



## storylines
The mission system also has storylines. Storylines are missions that are connected through one another. A storyline can not be added to the emailinbox when the prerequisite mission hasn't been completed.

### creating a storyline
In the editor window there is a menu called "storyline editor". Once clicked it will open an editor window in which you can use a node based editor to connect missions to create a storyline.
