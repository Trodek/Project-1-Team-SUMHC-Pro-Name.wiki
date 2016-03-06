# Game Design

## Narrative Structure

_"Year 2097 after Christ. Humans are not able to hold back an alien invasion. As a last resort, the UN has commissioned the strongest cyborg soldier from the legendary space batallion of death."_ - translated from [http://outzone.meodai.ch/index.html](http://outzone.meodai.ch/index.html).

The history takes place in the future, when an alien race invaded the Earth and as a last chance to win them, the strongest cyborg is selected. The game starts after this. You are the cyborg that have the responsability of removing the aliens of Earth.

## Basic Gameplay Mechanics

The player starts with a blaster-like weapon, it’s automatic and shoots only one bullet, in the direction the player is facing. The player can shoot at 16 different directions and move in 8 different directions. While playing the game you’ll find items with a C written on them, this items change your weapon.

The second weapon shoots 3 bullets in a cone in front of the player, this weapon does less damage per-shot but it has the advantage of being able to kill many enemies at once. The player cannot look in other directions while wielding this weapon.

Each time you shoot, you consume your ENERGY bar, this bar is constantly decreasing, and when it’s depleted the character dies. You can recharge this bar with 2 items (see below).

There are two types of items:

**Basic items:**

The C item, as we explained above switches your weapon between the blaster and the triple-shot weapon.
The P item, increases the damage of your weapon, you can upgrade it 2 times, once you have maxed the damage of the weapon you will no longer get P item.
The B item, this power up lets you use your secondary key, this key lets you throw a bomb that deals damage to all enemies that are on the screen, the maximum number of bombs is 10.
The E item, this item restores the energy of the character. The character current energy can be seen at the top left corner of the screen.

**Special Items:**

* RED: This item will give the player one extra life.

* WHITE: This item will grant the player a shield, the character will be able to take one additional hit.

* GREEN: The player maximum energy will be increased by 30%.

* BLUE: The character speed will increase by 50%.

* YELLOW: This item will give a new weapon called “SUPER BURNER”. This item is a flame thrower that has a great area of damage and deals a lot of damage to enemies.

* PINK: This item will give the player a weapon called “SUPER BALL”. This weapon might be the best in the game, what it does is rotate around the player while you are pressing the shoot button, when you release it the ball will quickly be released forward.

###LEVEL 1

**Basic Unit:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/ac36a2db95cd6e0dcbacab831c5db5b6.png) 

This is the most basic unit in the game. This enemy, like many others that appear later has a fixed path, the “only” thing the AI does is making them shoot at the player. Some of them are spawned in a stationary position, in this case the enemy won’t move either, but it will act as a turret that tries to shoot the player. When it shoots, the projectile will travel in a straight line from the direction that is shot from. You die if you touch it.

Hit Points: 

* Blaster: 1 hit without any upgrades.

* Triple-shot: 2 hits if not upgraded, 1 hit with any upgrade.

* Special Power-ups: 1 hit with any of them.

Drops: No drops.

Points: 390, if its color it’s different from the one in level 1, it gives 200 more points.



**Commander Unit:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/2f8469b6a8cfdd7a397ed2e235fa3e8c.png)

This is the second unit we see in this level, it will appear many times later. This enemy acts the same as the basic one.

Hit Points: 

* Blaster: 1 hit without any upgrades.

* Triple-shot: 2 hits if not upgraded, 1 hit with any upgrade.

* Special Power-ups: 1 hit with any of them.

Drops: This unit can drop any item, it commonly drops P and B. As explained in the basic items section, if your weapon is fully upgraded it won’t drop P items. The most common drop is B. It has a very small chance of dropping Special Items, it can drop any of them.

Points: 490


**Small_Turret:** 

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/75d54c446ef13b677015a7c78879e62d.png)

This is the third type of enemy we find as we progress through the first level. It acts as a basic unit, but it cannot move.

Hit Points:

* Blaster: 0 upgrades 2 hit/ 1 Upgrade 2 hit /2 Upgrade 1 hit

* Triple-Shot: 0 upgrades 3 hit/ 1 Upgrade 3 hit /2 Upgrade 2 hit

* Special Power-ups: 1 hit with all of them.

Drops: No drops.

Points: 410


**Enemy Transport Truck:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/25557f83c80ba690fd9fc964c923806f.png)

This is the 4th unit we find through the first level, this truck moves from the top of the screen to a certain position, then it starts spawning basic enemies and has the possibility of spawning a commander unit. Some of them spawn the enemies while they are moving. You die if you touch it.

Hit Points: 

* Blaster: 0 upgrades 20 hits /1 Upgrade 16 hits / 2 Upgrade 11 hits

* Triple-shot: 0 upgrades 30 hits /1 Upgrade 25 hits / 2 Upgrade 20 hits

* Special Power-ups: You cannot get any special weapon at this point in the game, it only appears in the first level so we cannot test how many hits it takes.

Drops: No drops.

Points: 10 per hit


**Big turret:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/714288eeb532d9491917a727ea5310d0.png)

As many enemies in this game, this turret only appears in the first level. It starts shooting in the direction the cannon is facing and it never stops unless you kill it.

Hit Points:

* Blaster: 0 upgrades 10 hits /1 Upgrade 6 hits / 2 Upgrade 2 hits

* Triple-shot: 0 upgrades 17 hits /1 Upgrade 12 hits / 2 Upgrade 7 hits

* Special Power-ups: You cannot get any special weapon at this point in the game, it only appears in the first level so we cannot test how many hits it takes.

Drops: No drops.

Points: 810


**Floating Missile Throwing Thing:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/87e955fd8aa2300a4208e4cb16fa560e.png)
  
This is one of the weirdest enemies in the game, it moves following a path (oval), and shoots big missiles. It’s quite fast and it appears in groups.

Hit Points:

* Blaster: 0 upgrades 4 hits /1 Upgrade 2 hits / 2 Upgrade 1 hits

* Triple-shot: 0 upgrades 7hits /1 Upgrade 4 hits / 2 Upgrade 2 hits

* Special Power-ups: You cannot get any special weapon at this point in the game, it only appears in the first level so we cannot test how many hits it takes.

Drops: No drops.

Points: 1490

**Weird level 1 little turret:** 

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/874e3597d428c487d95bab92068a5f41.png)

Another tower in the first level, this one cannot move, but it shoots at a high speed many bullets in a cone.

Hit Points:

* Blaster: 0 upgrades 5 hits /1 Upgrade 2 hits / 2 Upgrade 1 hits

* Triple-shot: 0 upgrades 10hits /1 Upgrade 5 hits / 2 Upgrade 2 hits

* Special Power-ups: You cannot get any special weapon at this point in the game, it only appears in the first level so we cannot test how many hits it takes.

Drops: No drops.

Points: 290


**BOSS 1**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/43a9b09822df7e189e0798935af3c0a4.png)

This is the first boss of the game, it consist of four enemies that move upward and downward. They shoot wherever the player is. 

The mechanic of this boss is pretty simple, you just have to dodge the bullets they shoot at you and you have to shoot at them until they explode. You will notice they have low HP when they are on fire.
The recommended strategy for this boss is having equipped the triple-shot weapon, because you can hit many of them with it. Using bombs also helps, because they do damage to all enemies that are on screen.

Hit Points:

* Blaster: 0 upgrades 33 hits to make it burn, then 18 to kill it/ 1 upgrade 25 to make it burn, then 15 to kill it/ 2 upgrades 21 hits to make it burn, then 12 to kill it.

* Triple-shot: 0 upgrades 100 hits to make it burn, then 32 to kill it /1 Upgrade65 hits to make it burn, then 24 to kill it. / 2 Upgrade 64 hits to make it burn, then 21 to kill it.

* Special Power-ups: You cannot get any special weapon at this point in the game, it only appears in the first level so we cannot test how many hits it takes.

Points: 6730 per enemy



###LEVEL 2

**Basic Unit**

**Commander**

**Orange Robot Knight:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/fa50fc1d8b3b9de5f2e5f83f59866937.png)

It just moves through a certain path and shoots when the player is in front of it.

Hit Points:
* Blaster: 0 upgrades 10 hits /1 Upgrade 5 hits / 2 Upgrade 2 hits

* Triple-shot: 0 upgrades 15hits /1 Upgrade 10 hits / 2 Upgrade 5 hits

* Special Power-ups: You cannot get any special weapon at this point in the game, it only appears in the first level so we cannot test how many hits it takes.

Drops: No drops.

Points: 430

**Blue Robot:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/6c6acc6559d494a3e5b2e9edd6cdb6e7.png)
 
It will either move in a fixed path or come out from the sides of the screen and stop. It shoots at a high speed.

Hit Points:

* Blaster: 0 upgrades 8 hits /1 Upgrade 5 hits / 2 Upgrade 2 hits

* Triple-shot: 0 upgrades 12hits /1 Upgrade 8 hits / 2 Upgrade 4 hits

* Special Power-ups: 1 hit with all of them.

Drops: No drops.

Points: 430

**Commander of Blue Robots:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/dd3a16d04bb65c581bceae9b19aff3a1.png)

Same behavior as the normal version.

Hit Points:

* Blaster: 0 upgrades 8 hits /1 Upgrade 5 hits / 2 Upgrade 2 hits

* Triple-shot: 0 upgrades 12hits /1 Upgrade 8 hits / 2 Upgrade 4 hits

* Special Power-ups: 1 hit with all of them.

Drops: This unit can drop any item, it commonly drops P and B. As explained in the basic items section, if your weapon is fully upgraded it won’t drop P items. The most common drop is B. It has a very small chance of dropping Special Items, it can drop any of them.

Points: 530


**Friendly looking robot with ball-wheels:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/03d908c1ed4df5c597abfe867120b2a5.png)

This enemy is extremely fast, but it doesn’t shoot very fast. It just follows a path.

Hit Points:

* Blaster: 0 upgrades 1 hits /1 Upgrade 1 hits / 2 Upgrade 1 hits

* Triple-shot: 0 upgrades 2hits /1 Upgrade 1 hits / 2 Upgrade 1 hits

* Special Power-ups: 1 hit with all of them.

Drops: No drops.

Points: 130

**Big Tank:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/f0a51d474a54744ab31c5a517352cea1.png)
 
This enemy looks like it should be able to take many hits, but it doesn’t, the difficult thing about this enemy is that it shoots 4 bullets at the same time, and they have a big hitbox, so it’s difficult to dodge them.

Hit Points:

* Blaster: 0 upgrades 7 hits /1 Upgrade 5 hits / 2 Upgrade 4 hits

* Triple-shot: 0 upgrades 14hits /1 Upgrade 10 hits / 2 Upgrade 7 hits

* Special Power-ups: 1 hit with all of them.

Drops: No drops.

Points: 820

**BOSS 2**

![](https://github.com/Trodek/Project-1-Team-SUMHC-Pro-Name/blob/master/Sprites/imatges%20design%20wiki/05a74e519d4d0a7eb617132550062e88.png)

This is the second boss of the game, and if you know how to beat it, this might be the easiest boss.
The boss does 5 different things. Basically he will attack you in different ways depending on your position. If you are at the right or the left side, he will attack you with machine guns, you can destroy each of them to make the fight easier. If you stay in the middle, he will throw laser balls with different paths, while it is throwing them, you can deal damage to the boss itself. While his health decreases he will be damaged and you’ll be able to see fire on his armor. It will randomly spawn a little robot that travels through the screen, also he will move forward leaving a small space for you, like almost every enemy in the game, if you touch it you die.

The best strategy is not moving from the middle of the screen and using bombs to erase the laser balls.

Hit Points:

* Blaster: 0 upgrades 125 hits /1 Upgrade 100 hits / 2 Upgrade 75 hits

* Triple-shot: 0 upgrades 250>x>200 hits /1 Upgrade 150 hits / 2 Upgrade 90 hits

* Special Power-ups: Around 20 super ball hits.

Points: 22070



###LEVEL 3

**Not so basic enemy:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/966bc99640f738a4b812bf92101a2d6d.png)

This enemy is based on the very basic one, the difference is that this one has not so predictable paths, so it’s more difficult to shoot at it.

Hit Points: 

* Blaster: 1 hit without any upgrades.

* Triple-shot: 2 hits if not upgraded, 1 hit with any upgrade.

* Special Power-ups: 1 hit with any of them.

Drops: No drops.

Points: 430

**Not so basic commander:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/e4d2b696a6adcc56b7efa26085a1a13a.png)

Same behavior as the basic one.

Hit Points: 

* Blaster: 1 hit without any upgrades.

* Triple-shot: 2 hits if not upgraded, 1 hit with any upgrade.

* Special Power-ups: 1 hit with any of them.

Drops: This unit can drop any item, it commonly drops P and B. As explained in the basic items section, if your weapon is fully upgraded it won’t drop P items. The most common drop is B. It has a very small chance of dropping Special Items, it can drop any of them.

Points: 530

**Armored robot:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/4a66dbb3f0be67404602abfe42db86ee.png)
 
This enemy has 2 phases. In the first one it has the armor on, and it shoots one big bullet, when you hit it enough, the armor is destroyed, and then it shoots 3 smaller bullets.

Hit Points:

* Blaster: 0 upgrades 13 hits /1 Upgrade 10 hits / 2 Upgrade 7 hits

* Triple-shot: 0 upgrades 20 hits /1 Upgrade 15 hits / 2 Upgrade 12 hits

* Special Power-ups: Around 2 seconds of super burner. 3 Super ball spins.

Drops: No drops.

Points: 500 

**Robotic wagon:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/ac0a994ce94154def709057378d777d6.png)

Like other enemies we’ve seen, this one follows a path, in this case we can actually see the path on the floor. It moves from left to right shooting 2 bullets at the direction it’s facing.

Hit Points:

* Blaster: 0 upgrades 9 hits /1 Upgrade 7 hits / 2 Upgrade 5 hits

* Triple-shot: 0 upgrades 15 hits /1 Upgrade 10 hits / 2 Upgrade 7 hits

* Special Power-ups: Around 1 second of super burner. 3 Super ball spins.

Drops: No drops.

Points: 1310

**Worm robot:**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/3a49be971fa3994d5c25ebeb54325afe.png)

This enemy spins around the floor and shoots at the player with every module.

Hit Points: 

* Blaster: 0 upgrades 8 hits /1 Upgrade 6 hits / 2 Upgrade 5 hits

* Triple-shot: 0 upgrades 13 hits /1 Upgrade 10 hits / 2 Upgrade 7 hits

* Special Power-ups: Around 1 second of super burner. 2 Super ball spins, 1 if you hit multiple modules at once.

Drops: No drops.

Points: 1850

**BOSS 3**

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/imatges%20design%20wiki/3539cd74e9ceddfca1b479fb87a5421f.png)

This boss is almost impossible without having your weapon upgraded at maximum, the boss mechanics are really simple, the boss will spawn little robots from the wholes it’s got at its sides, meanwhile, and the boss itself will shoot at the player.

The only time you can hit the boss is when he is about to attack you. 
As a special feature, the fight starts with the boss cutting a piece of the floor, so you don’t have much space to fight.

Hit Points: 

* Blaster: 0 upgrades 50 hits /1 Upgrade 38 hits / 2 Upgrade 26 hits

* Triple-shot: 0 upgrades 102 hits /1 Upgrade 73 hits / 2 Upgrade 51 hits

* Special Power-ups: Over 10 seconds of super burner. 15 Super ball spins.

Points: 40000

##Level Collisions 

As expected, you are not able to walk through all the positions on the map, it depends in the terrain you are. To manage this, a collision system is used. In the following image, you can see how it works for the first 3 levels. The green zone is the allowed part, the red zone means that the player collision and cant walk through this parts and the yellow zone represents the holes (if you fall in a hole, you lose a live).

![](https://raw.githubusercontent.com/Trodek/Project-1-Team-SUMHC-Pro-Name/master/Sprites/Map/collisionMap.jpg)

[Back Home](Home)