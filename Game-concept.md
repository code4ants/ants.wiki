# Introduction
Ant is an AI-building game in which you are given control of an army of ants, with the goal of earning points and being the first one to reach the 10000 pts mark. You don't control the ants directly but, instead, are allowed to code the AI of each ant. The ants will be as smart as you can program them to be. 

Naturally, you need programming skills and, because of the technology stack employed by the game, Java skills.

# Game world
The game world is composed of a 20x20 map. Each cell of the map can hold:
* nothing (be empty)
* a wall block
* an ant spawning point
* one or more ants (it is possible for more than one ant to occupy the same spot)
* possibly other game objects that will be defined later on

# Game rounds
A game round happens in each second and is composed of 5 steps: 
* Spawn
* Think
* Execute
* Resolve Conflicts
* Update Score.

**Spawn**: this step happens only each fifth round. A new ant is spawned for each player that has less than 10 ants on the map. If a player has 10 ants already, then no new ant is spawned for him. The new ants appear each in the cell that holds the spawning point for the respective player.

**Think**: the game asks each ant what it wants to do next. An ant can choose to move to one of the 4 directions, or commit suicide. As negative as it might sound, and though punished by the game with a score penalty, suicide is a good option for allowing new ants with new brains to be spawned on the map. Check the Suicide section below.

**Execute**: after each ant has the chance to analyze the current game state and decide on an action, the game allows the ants to execute the respective actions.

**Resolve Conflicts**: after ants have executed the action, the game resolves any conflicts that might appear between ants and between an ant and other objects on the map.

**Update score**: the score of each player is updated accordingly, based on any conflicts that have been resolved and any automated score increments that might be applied. See the Scoring section below for details.

# The ant
An ant is spawned on the map each fifth round, if the owning player has less than 10 ants on the map already. An ant has an HP score (HP means both health points and hit points; the value is the same). Each ant start with HP between 5 and 20 (randomly chosen). An 5HP ant is a weak one, whereas a 20HP and is the strongest ant that could be spawned. 

Each 2 rounds all the ants on the map receive +1HP. There is no boundary for HPs. An ant with 0HP or less is dead.

Ants can move in all 4 directions (up, down, left, right) and can commit suicide. An ant cannot move beyond the limits of the map (but it is also no penalty if it tries to, it is just left in the same position). 

Ants of the same team can share the same cell. Any number of ants of the same team can do this.

Ants of different teams can share the same cell but it is considered that they are attacking each other, so they are subject to the Resolve conflicts section. 

# The wall
Some cells on the map have walls in them. In most cases walls will surround the map, but they can also appear in the middle of the map.

A wall has 100HP, and does not receive new HPs as rounds pass. An ant that tries to hit a wall (walk in the cell occupied by a wall) is considered as attacking the wall. See Attack section below for details on resolving the attack.

Walls can be broken, if their HP reaches 0 or below.

# Resolving attacks
## Ant vs ant
One or more ants of the same team can be in the same cell with one or more ants of different teams. This is considered attack, and it will be resolved during the Resolve Conflicts step of a round.

When ants of different teams reach the same cell, the game will calculate the damage inflicted by each ant on all the other ants of different teams. Ants of the same team do not cause damage to each other (friendly fire).

Consider the following notation: *A{player_index}_{hp}*

**Case 1: A1_20 vs A2_30**
The game distributes the 20HP from A1 to A2, and the 30HP of A2 to A1. A1 remains with -10HP so it is dead, A2 remains with 10HP and survives. The player #2 receive 20 points in score (this increment is always equal to the HPs lost by all the ants involved in an attack, considering only the ants that survived).

**Case 2: A1_20, A1_20, A1_20 vs A2_50, A2_50**
The game distributes the 20HP of each of the 3 ants from A1 to the ants of A2. The distribution is calculated by splitting the HP of each ant to all the enemy ants. Therefore, first A1 inflicts 10 damage to each A2. So does second A1 and third A1. In turn, each A2 inflicts 50/3 damage to each A1. So first A2 inflicts 16 to each A1 (damage is rounded by flooring) and so does the other A2.

This leads to a damage of 32 for each A1, and a damage of 30 for each A2. All A1s die, and each A2 remains with 20HP. The P2 receives 60 points in score (equal to the HP lost by all his ants).

**Case 3: A1_80 vs A2_20, A2_20 vs A3_40**
The game takes first the A1, and distributes the 80HP to each enemy ant equally: 26 damage inflicted to both A2 and to A3 (80/3, rounded down). Then each A2 distributes the 20 HP to all enemy ants equally: 10 damage to A1 and A3, each. Then A3 distributes the 40 HP to each enemy ant: 13 damage to A1, A2 and A2.

In the end:
* A1 takes damage 10 (from first A2) + 10 (from second A2) + 13 = 33, remains with 47HP.
* both A2 take damage 26 (from A1) + 13 (from A3) = 39 each, both die
* A3 takes damage 26 (from A1) + 10 (from first A1) + 10 (from second A1) = 46, dies

Player #1 receives 33 points in score.

## Ant vs a wall
When an ant decides to move to the cell occupied by a wall, it is considered an attack from the ant to the wall. The resolving is similar to ant vs ant, considering the current HP of the wall (default 100) and the current HP of the ant. It is also possible that more than one ant decides to move in the same wall cell.

After resolving the conflicts, if the wall remains with at least 1HP, then it remains on the map. Its HP does not regenerate, remains as it is (next time an ant will have an easier job with that wall cell). If the wall remains with 0HP or less, it disappears from the map. 

What is different from the ant vs ant attack is that attacking a wall by an ant is considered suicide, and the player that owns the ant will have its score decremented with the HP lost by the ant in the wall attack if the ant dies. If the ant survives the attack (which means the wall lost the attack and is bye-bye) then no score penalty is applied

An interesting case here are the maps surrounded by walls, which forces the ants to avoid the wall boundaries, otherwise being inflicted with damage, probably dying (if the ant has less than 100HP) and probably causing important score penalties to the players.

# Update Score
At the end of each round, the players' score values are updated.

The score changes by the following actions:
* ants attacking other ants trigger score increments if the ants survive the attack, and the increment is equal to the HPs lost by surviving ants in the battle. Only the HPs lost by surviving ants is counted.
* an ant that commits suicide in the Thinking step triggers -10 points
* an ant that commits suicide against a wall triggers a score penalty equal to the HP of the respective ant. Only ants that die in the wall attack are counted

The first player that reaches 10000 score points wins. In case of a tie, the player with most HP in current ants wins. In case of tie again, all tied players win.

# Player control (aka How do I play?)
The game server runs on a central machine, and keeps track of everything that has been discussed so far. The players connect to the game server with their Ants clients, and upload compiled Java classes, which are then used by the game server for the new ants that are spawned.

When the game begins, since no player has submitted yet an ant brain implementation, no ants are spawned. Once a player submits a class, the game starts spawning ants for that player, one at each 5 seconds (one round per second, Spawning step takes place at each fifth round). The spawned ants will use the latest submitted ant brain class, and each ant will maintain that brain implementation for the entire lifetime. 

As soon as a player submits a new ant brain class, all the newly spawned ants will use the new brain class. Existing ants are not affected (their brains implementation remains the one from the spawning time).

# Ant suicide
TODO