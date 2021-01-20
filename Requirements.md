# Requirements

Goal: To simulate the battle rules of the single battle format of the 4th generation Pokemon games (Diamond, Pearl, Platinum, HeartGold, SoulSilver).

## Before the Battle

- Each Trainer must have a party of no less than 1 and no more than 6 Pokemon.
- Each Trainer must have a Pokemon designated as the first one to be sent out in battle once it begins.

### Pokemon

Each Pokemon in each Trainer's party will:
- Have a species name (e.g. Bulbasaur)
- Have a nickname (if this is not set, then the species name is the default).
- Have a level, ranging from 1 to 100. A Pokemon's level influences the actual stats of the Pokemon.
- Have an Ability. Abilities have various effects.
- Have 1-2 types. There are 17 types that a Pokemon can have.
- Have a set of base stats. These are values that range from 1 to 255 that influence the actual stats of the Pokemon. The six base stats correspond to the six actual stats: HP (Hit Points), Attack, Defense, Sp. Attack (Special Attack), Sp. Defense, and Speed. All Pokemon in the same species (and that are in the same Forme if one species has multiple ex. Wormadam) share the same base stats.
- Have a set of individual strengths (commonly referred to as individual values, or IVs). These are a set of 6 values that correspond to each actual stat and range from 0 to 31, and influence the actual stats of a Pokemon. They can vary between members of the same species.
- Have a set of 'base points' (commonly referred to as effort values or EVs). These are a set of 6 values that correspond to each actual stat and range from 0 to 255, but their total between all six values cannot exceed 510. These influence the actual stats of a Pokemon, and can vary between members of the same species.
- Have a Nature. There are 25 Natures, and each Nature increases an actual stat by 10% (excluding HP) and decreases another by 10% (excluding HP). Some Natures increase and decrease the same stat, effectively leading to no change.
- Have a set of stats (referred to earlier as actual stats). Stats are values that, before battle, effectively range from 4 to 669 for non-HP stats and 1 to 714 for HP. Stats are computed using the values above: base stats, IVs, EVs, level, and Nature.
- Have a held item (or lack thereof). Held items can have various effects from boosting a Pokemon's stats during battle to changing a Pokemon's Forme before it.
- Have a set of moves. A Pokemon can have no less than 1 move and no more than 4.

### Moves

Each move that each Pokemon has will:
- Have a name.
- Have a type.
    - One move, Curse, is '???' type, and is the only move of this type.
- Have a category: physical, special, or status. Physical moves calculate damage using its user's Attack stat and its target's Defense, and special moves calculate damage using its user's Sp. Attack stat and its target's Sp. Defense. Status moves do not deal damage directly.
- Have a maximum number of Power Points (PP). Each time a move is used during battle, a PP is expended. When a Pokemon runs out of PP for a move, it can no longer use that move. The maximum number of PP a move has can be increased to a higher number than the base maximum for that move, but there is a limit to how much the maximum can be increased.
- Have a priority. This is represented using an integer ranging from +5 to -7. This is used to determine which moves go before others. Pokemon using moves in the same priority bracket compare each other's Speed to determine who goes first, otherwise moves in higher priority brackets go before moves in lower ones.

Many moves will:
- Have a power. This is expressed as an integer in some multiple of 5, capped at 250. Physical and special moves have this variable, while status moves do not. This value effects how much damage a move will do - moves that have higher power do more damage. 
    - Moves that have variable power or always deal exactly enough damage to knock out the opposing Pokemon do not have a listed power.
- Have an accuracy. This is expressed as an integer between 30 and 100 (inclusive) that is some multiple of 5. Represents the percentage odds of a move landing given no changes to the user's accuracy during battle or it's target's evasion. Some physical, special, and status moves have this variable. 
    - Physical and special moves that cannot miss and bypass the accuracy check do not have an accuracy.
    - Status moves that target the user cannot miss and have no accuracy.
- Have a side effect. These can vary widely. 

## During the Battle

### Start of the Battle

Each Trainer is to send out the Pokemon in their party designated as the first one to send out. (If this is a wild Pokemon battle,only the wild Pokemon encountered is sent out.) If any of these Pokemon have an Ability that activates when the Pokemon is sent into battle, it activates now. If more than one Pokemon have an Ability that activates as they are sent into battle, the Pokemon with the higher Speed stat has their Ability activate first. If all battling Pokemon have the same Speed stat, the order in which the Abilities activate is chosen randomly. 

### Main Battle Loop

Each battler chooses from one of these options per turn:
- Use a move: select a move from the current active Pokemon to attack an opposing Pokemon with.
- Use an item: select an item from one's Bag to either increase a Pokemon's stats, or heal its HP.
- Switch Pokemon: choose another Pokemon from among the party to switch the current Pokemon out to.
- Run away: flee the battle if its against a wild Pokemon, ending the battle. A battle against a Trainer cannot be fled from.

Each turn all priority brackets are evaluated starting from the highest to the lowest and each action that is chosen for each Pokemon is carried out. If multiple Pokemon take an action in the same priority bracket, the Pokemon with the higher Speed go first. If all Pokemon in the same priority bracket have the same Speed, the one that goes first is chosen randomly from among them. All of these actions *except for using a move* occur in the highest priority bracket, one higher than the highest priority a move can have. 

(The only exception is the move Pursuit, which always occurs before a Pokemon switches out.)

#### Using a Move

When a physical or special move is used, it deals damage (loss of HP) to the target, then any side effects that the move have a chance to occur. Damage to target Pokemon is computed using this formula:

![2 times Level all over 5 plus 2 preceding quantity surrounded by parentheses times Power times quantity effectiveAtk over effectiveDef entire preceding quantity over 50 entire preceding quantity plus 2 entire preceding quantity times Modifier]()



