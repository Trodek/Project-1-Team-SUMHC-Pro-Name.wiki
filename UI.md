# User Interface Analysis

## Menu Interface

### Copyright Information

This screen appear when we switch on the game machine, it shows a message about the use of the game and the copyright law.

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_start_copyright.png)

### Top Scores panel

Just after the copyright screen the first thing that appears is teh top score information panel. This panel shows the top scores of the day (just stores the scores since the machine has been switched on). this panel appears also after the demostration.

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_score.png)

### Main Menu

After the Top Score panel, the main menu appears with an animation that move the player from the bottom to the middle of the screen and the title is build with several animations in the letters. In this screen you can see the last players scores and the best score of the day at the top.If there aren't any credits, in the middle of the screen the message "Please insert coin" appears. Once you insert a coin, the message will change to "Please push only one player start button". At the bottom, appears the number of available credits. 

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_maintitle.png)

If there are more than 2 credits, a second character sprite will appear behind the first one and the middle text will be "Please push one or two player start button".

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_maintitle2.coins.png)

### Demostration

This screen, contains the same as the Main Menu with some changes:
* In the middle, the character is replaced for a gameplay in 2 player mode.
* At the top, we can see the energy of the players and 0 lives left (more in detail in the game ui section below)  
* At the bottom you can see the special attacks availables for each player.

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_demo.png)

## Game UI

### Game introduction and end.

When you start a new game an UI screen with some introduction story appear:

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/UI_intro.png)

When you complete the game another UI screen congratulating appears and restart the game from the first level (with increased difficult)

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_endgame.png)

### Single player

In the followinig image, we can see the in game UI:

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_game1p.png)

In the UI we can see the following information:
* 1. The player energy bar (below we will see the changes depending on the amount of energy).
* 2. Player Score.
* 3. Player lives (show the number of times you will resurect if you die).
* 4. Number of special attacks availables.
* 5. Second player information. If you have available credits the message will be "2P Push Button" otherwise it will be "Please Insert Coin".
* 6. Top score saved.

**Energy Bar possibilities**

* If the bar have more than 7 energy will be like the previous image.
* If the bar have less than 7 energy, an empty energy message will appear. As less energy you have, faster it will blink.

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_emptyenergy.png)

* If you die because you are empty of energy, the message will appear in top of your corpse.

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_death_emptyenergy.png)

**Stage End**

If you are able to finish one stage, a special ui square will appear in the middle of the screen congratulating you and adding to your score 5000 points for each special attack you still have. The points will be substracted from the second bonus score number when they are added to your score.

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_stage_clear.png)

**Death**

If you run out of lives, the game over screen will appear:

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_gameover.png)

First, the text will appear in the level and then it will become black like in the previous image.

After a moment, the submit score screen will appear. This allow you to enter 3 characters as an identifier and save your score.

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_savescore.png)

Then, a Top score screen will appear, and if you are one in the top, your score will blink. There will be 5 preset scores with the identifier "???"

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_topscores.png)

Finally, a continue screen will appear and let you continue from the last check point uisng an available credit or inserting a coin (dependig on that the message in the top area for player one will change as described for the second player opitions)

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_continue.png)

### Two players

There are some differents when the game is played in 2 players mode.

* The UI appears in both sides of the screen, one for each player

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_game2p.png)

* When one of the players run out of lives, can reappear in the game using one credit or inserting a coin (the message change as explained befor).

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_game2p_die_withcoin.png)

* When both players run out of lives, appears the continue UI inside the game, then appears the gameover and returns to the Menu interface sequence:

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_continue2p.png)

* Save score screen appears inside the game when one of the players run out of lives.

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_savescore2p.png)

* When you finish a stage in two players mode, the extra punctuation screen apears like this one:

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Ui/ui_stage_clear2p.png)

[Back Home](Home)