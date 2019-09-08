#Keeping it simple
  + The idea is to keep the enemy programing simple without being predictable
## Primary focus
  + An enemy class will ahve a 'primary focus' for a given turn. This is varible for each enemy class, but they will share a certain set.
  + In general this will look like a symbol indicating "Highest HP" or "Lowest HP" meaning that for the turn they will go after the player with in line of sight that meets the requirement. if 2 players meet the requiremnt then the enemy will move to maximize the number of players they can influence.
  + Using skill. will generally refer to one of the skills on the enemy base card. if the enemy doesn't have a numbered skill that high then the enemy will use the next closest skill.
  + Champion gain surge on their skills based on which is drawn. 
  + The programming will also define +/- to the base move and attack.