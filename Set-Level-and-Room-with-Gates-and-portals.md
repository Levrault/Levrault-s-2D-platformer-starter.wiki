## Level
Level must be set on the level node. The world to be loaded and the room to spawn

### Adding new room or create new level
Every new contents must added inside the `Autoload/LevelManager.gd`


## Gate

Gate are used to make a Room to Room navigation inside the same level. They must be linked to another Gates from the destination room.


## Portal

Portal are gates but optimized to load a new level and all his room. Could be used to add a better loading screen since you load a whole new world. 


## Hidden room gate

A room in room gate, it doesn't change or load a new scene, it only change the camera limit. Should be use to create some hidden room.