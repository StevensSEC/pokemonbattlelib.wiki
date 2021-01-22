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
- Have a Friendship value. 

### Moves

Each move that each Pokemon has will:
- Have a name.
- Have a type.
    - One move, Curse, is '???' type, and is the only move of this type.
- Have a category: physical, special, or status. Physical moves calculate damage using its user's Attack stat and its target's Defense, and special moves calculate damage using its user's Sp. Attack stat and its target's Sp. Defense. Status moves do not deal damage directly.
- Have a maximum number of Power Points (PP). Each time a move is used during battle, a PP is expended. When a Pokemon runs out of PP for a move, it can no longer use that move. The maximum number of PP a move has can be increased to a higher number than the base maximum for that move, but there is a limit to how much the maximum can be increased.
- Have a priority. This is represented using an integer ranging from +5 to -7. This is used to determine which moves go before others. Pokemon using moves in the same priority bracket compare each other's Speed to determine who goes first, otherwise moves in higher priority brackets go before moves in lower ones.

Many moves will:
- Have a power value. This is expressed as an integer in some multiple of 5, capped at 250. Physical and special moves have this variable, while status moves do not. This value affects how much damage a move will do - moves that have higher power do more damage.
    - Moves that have variable power or always deal exactly enough damage to knock out the opposing Pokemon do not have a listed power.
- Have an accuracy value. This is expressed as an integer between 30 and 100 (inclusive) that is some multiple of 5. Represents the percentage odds of a move landing given no changes to the user's accuracy during battle or it's target's evasion. Some physical, special, and status moves have this variable.
    - Physical and special moves that cannot miss and bypass the accuracy check do not have an accuracy.
    - Status moves that target the user cannot miss and have no accuracy.
- Have a side effect. These can vary widely.

## During the Battle

### Start of the Battle

Each Trainer is to send out the Pokemon in their party designated as the first one to send out. (If this is a wild Pokemon battle,only the wild Pokemon encountered is sent out.) If any of these Pokemon have an Ability that activates when the Pokemon is sent into battle, it activates now. If more than one Pokemon have an Ability that activates as they are sent into battle, the Pokemon with the higher Speed stat has their Ability activate first. If all battling Pokemon have the same Speed stat, the order in which the Abilities activate is chosen randomly.

### Main Battle Loop

Each battler chooses from one of these options per turn, all of which use up the turn:
- Fight (Use a move): select a move from the current active Pokemon to attack an opposing Pokemon with.
- Bag (Use an item): select an item from one's Bag to either increase a Pokemon's stats, or heal its HP.
- Pokemon (Switch Pokemon): choose another Pokemon from among the party to switch the current Pokemon out to.
- Run (Run away): flee the battle if it's against a wild Pokemon, ending the battle. A battle against a Trainer cannot be fled from.

Each turn all priority brackets are evaluated starting from the highest to the lowest and each action that is chosen for each Pokemon is carried out. If multiple Pokemon take an action in the same priority bracket, the Pokemon with the higher Speed go first. If all Pokemon in the same priority bracket have the same Speed, the one that goes first is chosen randomly from among them. All of these actions *except for using a move* occur in the highest priority bracket, one higher than the highest priority a move can have.

(The only exception is the move Pursuit, which always occurs before a Pokemon switches out.)

#### Fight (Using a Move)

##### Physical and Special Moves

When a physical or special move is used, it deals damage (loss of HP) to the target, then any side effects that the move has a chance to occur. Damage to target Pokemon is computed using this formula:

[[https://github.com/StevensSEC/pokemonbattlelib/blob/main/wiki/damage_formula.png]]

and *Modifier* is made up of

`Modifier = Targets * Weather * Critical * random * STAB * Type * Burn * other`

Here's the meaning and value of each factor of *Modifier*:
- *Targets* is either 0.75 or 1. Its 0.75 if the move targets multiple opponents, and 1 if it only targets one opponent.
- *Weather* is 0.5, 1, or 1.5. If a Water-type move is used during rain, or a Fire-type move is used during harsh sunlight, this value is 1.5. If a Fire-type move is used during rain or a Water-type move is used during harsh sunlight, this value is 0.5. Otherwise, this value is 1.
- *Critical* is 1 or 2. This value is 2 when the move used is a critical hit, and 1 otherwise.
- *random* is a random percentage between 0.85 and 1.00 (inclusive).
- *STAB* (same-type attack bonus) can be 1, 1.5, or 2. This value is 1.5 if the type of the move matches one of the user's types. This value is 2 if the move matches one of the user's types and the user has the Ability Adaptability. Otherwise, this value is 1.
- *Type* is 0, 0.25, 0.5, 1, 2, or 4. These values correspond the type effectiveness of the move against the target's types:
    - 0 if the target has any type that makes the move ineffective against that type (e.g. Normal-type move targeting Ghost type, Normal-type move targeting Ghost-Psychic type)
    - 0.25 if the target would resist the move with both of its types (e.g. Fire-type move targeting a Dragon-Water type)
    - 0.5 if the target would resist the move with only one of its types (e.g Fire-type move targeting a Water type, Fire-type move targeting a Normal-Water type)
    - 1 if the move has normal effectiveness against the target type (e.g. Normal-type move against a Normal type)
    - 1 if the move is super effective against one of its target's types but not very effective against the other (Fire-type move targeting a Bug-Water type)
    - 2 if the move is super effective against only one of its target's types (e.g. Fire-type move targeting a Grass type)
    - 4 if the move is super effective against both of its target's types (e.g. Fire-type move targeting a Grass-Bug type)
- *Burn* can be 0.5 or 1. Burn is 0.5 if the user has the burned status condition, its Ability is not Guts, and its using a physical attacking move. Otherwise, it's 1.
- *other* can be any value between 0 and 4 (inclusive). *other* is influenced by various Abilities, items, and move side effects and will be discussed in further detail in another section.

The value of each step in the damage calculation is done using truncated integer division - any decimal that would occur as the result of a division operation is truncated and rounded down to the nearest integer. If the returned value of this calculation would be 0, it is set to 1 instead.

Each physical or special move has a chance of landing a critical hit. The odds of this occurring are discussed in further detail in the ‘In-battle stat changes section’.

##### Status Moves

Status moves do not deal damage directly, and can inflict a status condition, raise or lower stats, change the weather conditions, and some other effects.

#### Bag (Using an item)

There are four kinds of items that can be used by a Trainer during a Pokemon battle:

HP/PP Restore items: these items recover a Pokemon’s HP or PP. These cannot be used during a battle against another player Trainer, but can be used during a battle against an NPC Trainer, or a wild Pokemon battle. These items include:
- HP Restoring:
- Potion
- Super Potion
- Hyper Potion
- Max Potion
- Full Restore
- Berry Juice
- Energy Powder
- Energy Root
- Fresh Water
- Lemonade
- Moomoo Milk
- Rage Candy Bar
- Sacred Ash
- Soda Pop
- Aguav Berry
- Enigma Berry
- Figy Berry
- Iapapa Berry
- Mago Berry
- Oran Berry
- Sitrus Berry
- Wiki Berry
- PP Restoring:
- Elixir
- Ether
- Leppa Berry
- Max Elixir
- Max Ether
Status Restore: these items can cure all non-volatile status conditions and some volatile ones. These cannot be used during a battle against another player Trainer, but can be used during a battle against an NPC Trainer, or a wild Pokemon battle. These items include:
- Antidote
- Aspear Berry
- Awakening
- Persim Berry
- Blue Flute
- Burn Heal
- Cheri Berry
- Chesto Berry
- Full Heal
- Full Restore
- Heal Powder
- Ice Heal
- Lava Cookie
- Lum Berry
- Max Revive
- Old Gateau
- Paralyze Heal
- Pecha Berry
- Rage Candy Bar
- Rawst Berry
- Red Flute
- Revive
- Revival Herb
- Sacred Ash
- Yellow Flute
Poke Balls: Used for catching wild Pokemon - can only be used during Wild Pokemon battles. Using a Poke Ball of any kind during a Trainer battle causes the opposing Trainer to block the Poke Ball, consuming it and wasting the user’s turn. Poke Ball items are as follows:
- Poke Ball
- Great Ball
- Ultra Ball
- Master Ball
- Safari Ball
- Fast Ball
- Level Ball
- Lure Ball
- Heavy Ball
- Love Ball
- Heavy Ball
- Friend Ball
- Moon Ball
- Sport Ball
- Net Ball
- Nest Ball
- Repeat Ball
- Timer Ball
- Luxury Ball
- Premier Ball
- Dive Ball
- Dusk Ball
- Heal Ball
- Quick Ball
- Park Ball
Battle Items: battle items are items that temporarily change the stats of a user’s Pokemon, similar to some status moves. Battle items can be used during wild Pokemon battles and battles with NPC Trainers, but not during battles with other player Trainers. The battle items are as follows:
- X Attack
- X Defense
- X Sp. Atk
- X Sp. Def
- X Speed
- X Accuracy
- Dire Hit
- Guard Spec.

#### Pokemon (Switching out)

A Trainer may use their turn to switch their currently active Pokemon for any other Pokemon in their party that has more than 0 HP remaining (has not Fainted). If there are no other Pokemon in the Trainer’s party that have HP remaining, a Trainer effectively cannot choose this option.

#### Run (Running away)

A Trainer or Roaming Pokemon may use their turn to try and run away. This can only be done during a battle with a wild Pokemon - battles with an NPC Trainer cannot be escaped. Selecting Run during a battle with a player Trainer forfeits the battle, ending the battle with a loss for the user if the other player did not choose to run on the same turn, or with a draw if the other player did choose to run on that turn.

When a Trainer attempts to run away from a wild Pokemon battle, a calculation using the Speed of the combatants is performed to see if the Trainer is successful. The formula for this calculation is as follows:


[[https://github.com/StevensSEC/pokemonbattlelib/blob/main/wiki/escape_formula.png]]


If the Trainer is successful, the battle ends immediately. If the Trainer is not successful, the wild Pokemon uses a move and the Trainer’s turn is skipped.

There are various abilities and Moves that may prevent a Trainer from escaping. If these are in effect, a message will display when trying to select the option informing the Trainer that they cannot escape, and they will be allowed to continue with their turn.

A Roaming Pokemon can also use their turn to try and run away. Roaming Pokemon try to flee every turn. Unlike when a Trainer attempts to run away from a battle, a Roaming Pokemon attempting this does not get an elevated priority. Roaming Pokemon can only fail to flee if prevented from doing so due to the effect of an Ability or move. If under the effect of an Ability or move that prevents them from running away, they will instead use a move.

### Battle State

There are various ways that the state of a battle can change, besides the active Pokemon losing HP and PP. Non-volatile status conditions are relatively permanent detriments to a Pokemon that a Pokemon can only be afflicted by one at a time. Multiple volatile status conditions can affect a Pokemon at once, but are relatively less permanent. In-battle stat changes increase or decrease a Pokemon’s stats while it is the active Pokemon. The effect of weather varies.

#### Status Conditions

Status conditions are conditions inflicted by a Pokemon’s moves. Many status conditions deal damage equal to a fraction of a Pokemon’s HP, at “the end of each turn”. This refers to the period of time during a round of a battle after all Pokemon/Trainers have acted. 

##### Non-volatile status conditions

Non-volatile status conditions are relatively permanent, but a Pokemon can only be affected by one at a time. Non-volatile status conditions do not dissipate when a Pokemon is switched or the battle has ended. Here are the the non-volatile status conditions:

- Burn: A burn inflicts damage equal to ⅛ of the Pokemon’s max HP at the end of each turn. Additionally, it reduces the damage that physical moves can inflict, as discussed in the section on damage calculation. Fire-type Pokemon cannot be burned.
- Freeze: A frozen Pokemon cannot take action (use a move) for an indeterminate amount of turns. Each turn, including the turn the Pokemon is frozen on, when the Pokemon would take its action, there is a 20% chance for the Pokemon to thaw out and take its action. If a frozen Pokemon is affected by a damaging Fire-type move, it thaws out immediately.
- Paralysis: A paralyzed Pokemon has its Speed reduced by 75%. Additionally, there is a 25% chance that on its turn it will be unable to take an action.
- Poison: A poisoning inflicts damage equal to ⅛ of the Pokemon’s max HP at the end of each turn, after all Pokemon/Trainers have acted during the battle.
- Bad Poison: A bad poisoning inflicts damage equal to 1/16 of the Pokemon’s max HP at the end of each turn. Each subsequent turn, it inflicts damage equal to the damage dealt by poisoning last turn + an additional 1/16 of the Pokemon’s max HP. (Thus, on the first turn the damage inflicted is 1/16 of max HP, 2nd is 2/16,... and so on.)
- Sleep: A sleeping Pokemon is unable to use any moves except for Snore and Sleep Talk. A Pokemon remains sleeping for a random amount of turns between 1 and 5 (inclusive) after sleep is inflicted. 

##### Volatile status conditions

Volatile status conditions tend to last for less time than non-volatile status conditions but a Pokemon can be afflicted by several volatile status conditions at once, as well as a non-volatile one. Here are the volatile status conditions:

- Bound: A bound Pokemon is dealt 1/16 of its max HP at the end of each turn. This lasts for a random amount of turns between 2 and 5 (inclusive). The probability for a lower amount of turns is higher than a higher amount of turns, however. A bound Pokemon cannot escape from battle and cannot switch out.

#### In-battle stat changes
#### Weather
### End of Battle
### Shift vs. Set
## Miscellaneous
### All Natures and the stats they affect
### Type effectiveness chart
### List of Pokemon whose base stats vary by Forme
### List of moves that have no listed power
### List of moves that have no listed accuracy
### What can affect the *other* factor in damage calculation

