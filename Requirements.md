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
- Have a movelist. This is the list of moves that a Pokemon is eligible to learn.
- Have a learnset. This is the list of moves that a Pokemon learns as they level up.
- Have a Friendship value. This influences the power of certain moves. 
- Have an experience point yield. This is the amount of experience points this Pokemon would provide another Pokemon if it were to be defeated in the possession of an NPC Trainer or as a wild Pokemon.
- Have a 'base point' (effort value) yield. This is which of the 6 stats' base point values and by how much this Pokemon would provide another Pokemon if it were to be defeated in the posession of an NPC Trainer or as a wild Pokemon. For example, a Venusaur has an effort value yield of 2 Sp. Atk points and 1 Sp. Def point, and defeating a Venusaur caught by an NPC Trainer would cause the Pokemon in battle to gain that many EVs, if they have less than 510. 
- Have a total experience points gained. This influences the Level of the Pokemon.
- Have an original Trainer ID. This is a number between 00000 and 65535 that is generated at the start of a player Trainer's game and identifies who the first Trainer who caught this Pokemon was.
- Have an original Trainer name. This is the name of the Trainer who own the Original Trainer ID.
- Have an experience group. This is a function that determines a Pokemon's level in relation to its total experience points gained.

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

HP Restoring:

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

 PP Restoring:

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

- Bound: A bound Pokemon is dealt 1/16 of its max HP at the end of each turn. This lasts for a random amount of turns between 2 and 5 (inclusive). The probability for a lower amount of turns is higher than a higher amount of turns, however. A bound Pokemon cannot escape from battle and cannot switch out. The moves that inflict the bound status condition are as follows:
    - Bind
    - Clamp
    - Fire Spin
    - Magma Storm
    - Sand Tomb
    - Whirlpool
    - Wrap
- Can't escape: A Pokemon that cannot escape is unable to switch out or flee as long as that Pokemon is trapped on the field. A Pokemon with the "can't escape" status condition can still switch out if they use a move that switches them out or they are holding a Shed Shell.
- Confusion: A confused Pokemon has a 50% chance to hit itself instead of executing a move on its turn. Confusion wears off after between 1 and 4 (inclusive) turns where the confused Pokemon makes an attack. When the Pokemon attacks itself, it takes damage as though it had used a 40 power typeless physical attack on itself.
- Cursed: A cursed Pokemon takes damage equal to 1/4 of its HP at the end of each turn. This lasts until the affected Pokemon faints or it is switched out. 
- Embargo: A Pokemon under the effect of Embargo cannot use its held item, the effects of its held item are negated, its Trainer cannot use items on it, and it cannot use the move Fling. This condition lasts for 5 turns.
- Flinch: A flinching Pokemon is unable to attack for 1 turn. This status condition can only occur if the Pokemon has not already used its move that turn.
- Heal Block: A Pokemon affected by the move Heal Block is prevented from using moves that only restore HP with no other effect. It is unaffected by moves used by other Pokemon that would heal them. A Pokemon affected by Heal Block can still use moves that drain HP to deal damage, but not to restore HP. The Leftovers, Shell Bell, and Black Sludge can still be used to restore HP. Trainers can still use items to restore the Pokemon's HP.
- Identified: A Pokemon that identifies another Pokemon ignores the evasion of the identified Pokemon. An identified Pokemon can be affected by Normal and Fighting-type moves, even if they are a Ghost type. An identified Pokemon can be affected Psychic-type moves, even if they are a Dark type.
- Infatuation: A Pokemon that is infatuated cannot attack 50% of the time. 
- Leech Seed: A Pokemon affected by Leech Seed loses 1/8 of its max HP at the end of each turn. Its opponent (even if that opponent was not the same one who used Leech Seed) regains the same amount of HP the other Pokemon lost.
- Nightmare: Nightmare can only affect a sleeping Pokemon. The sleeping Pokemon loses 1/4 of its max HP each turn. If the sleeping Pokemon awakens, this condition ends.
- Perish Song: A Pokemon that is affected by Perish Song will faint in three turns. The affect of Perish Song wears off if the Pokemon is switched out.
- Taunt: A Taunted Pokemon cannot use any staus moves for a random amount of turns between 2 and 4 (inclusive). This includes status moves that can turn into damaging moves. 
- Torment: A Pokemon under the affect of Torment cannot use the same move twice in a row. If the Pokemon is locked into using the same move due to holding a Choice item or due to only having one remaining move with PP, it is forced to use Struggle every second turn.
#### Battle Status

A battle status (volatile battle status) is a typically self-inflicted state that will wear off when a battle is over or when the Pokemon affected by it switches out. Much like volatile status conditions, volatile battle statuses can be in affect at the same time as other volatile battle statuses, volatile status conditons, and one non-volatile status condition.

- Aqua Ring: When a Pokemon is under the affect of Aqua Ring, it heals by 1/16 of its maximum HP each turn.
- Bracing: A Pokemon that has braced itself will always be left on 1 HP after suffering any damage from an attacking move, regardless if it would have dealt enough to leave it at 0 HP.
- Charging turn: A Pokemon that takes a turn to charge a move cannot act. If a Pokemon is holding a Power Herb, it can skip the charging turn of a move that takes a turn to charge, consuming the Power Herb.
- Center of attention: If a Pokemon is the center of attention, all other opposing Pokemon are forced to attack that target instead of their intended one for the rest of the turn, if it is a valid target for that move. 
- Defnese Curl: If a Pokemon uses Defense Curl, the power of Rollout and Ice Ball are doubled for that Pokemon.
- Rooting: A Pokemon that is rooted restores 1/16 of its HP at the end of each turn, and cannot switch out or flee. It cannot be forced to switch out by the affects of moves that force a switch. The Pokemon cannot be affected by Magnet Rise. Flying-type Pokemon that are rooted become susceptible to Ground-type moves.
- Magic Coat: A Pokemon affected by Magic Coat will cause most status moves targeting it to be reflected back onto its user. This lasts for one turn.
- Magnet Rise: A Pokemon affected by Magnet Rise is immune to Ground-type attacks. The affected Pokemon is immune to the damage from Spikes, Toxic Spikes, and is unaffected by Arena Trap. The effect of Magnet Rise ends if Gravity is used, or the affected Pokemon uses Ingrain. If the Pokemon begins holding an Iron Ball, the effects of Magnet Rise ends. The effects of Magnet Rise end after 5 turns.
- Minimize: A Pokemon that is affected by Minimize will take double damage from Stomp.
- Protection: A Pokemon that is affected by protection will be unaffected by damaging moves and status moves during that turn. Some moves can still affect a Pokemon affected by protection:
    - Feint
    - Shadow Force
    - Curse (used by a Ghost type)
    - Future Sight's damgage
- Recharging turn: A Pokemon that successfully uses some moves must spend the next turn recharging and cannot perform an action (use a move).
- Semi-invulnerable turn: Some moves cause the user to enter a semi-invulnerable state where many moves will miss, even ones that never miss. A Pokemon in a semi-invulnerable state with No Guard can still be hit, and a Pokemon with No Guard targeting an opponent in a semi-invulnerable state can still be hit. A Pokemon that has the "taking aim" battle state can still hit a Pokemon in a semi-invulnerable state. The semi-invulnerable state can skipped if its user consumes a Power Herb. 
- Substitute: A Pokemon that uses Substitute lowers its HP by 1/4 and becomes affected by the Substitute battle state. This battle state prevents the Pokemon from being affected by damaging moves. Instead, damaging moves will be directed towards the substitute, which lasts until the HP of the substitute (the HP used to create it) is lowered to 0. A Pokemon protected by a substitute also cannot be affected by stat-lowering status moves or status condition afflicting status moves.
- Taking aim: A Pokemon that is taking aim will have its next damage-dealing move land without fail, at which the effect ends.
- Transformed: A Pokemon that is transformed is a copy of a target opponent. The Pokemon will adopt the current species, form, gender differences, type, stats (except for current and maximum HP), stat modifications, moves, Ability, and cry of the target. Transform does not cause the transformed Pokemon to adopt the friendship, status conditions, or held item of its target. The user's original moves and Ability will be unusable as long as it is transformed. All moves copied by Transform
    will initially have 5 remaining HP, except any moves whose max PP is lower than 5. 
- Withdrawing: The Pokemon cannot act for one turn, similar to the "charging up" battle state. The Pokemon has its Defense rise by one stage.

#### In-battle stat stages

During a battle, a Pokemon's stats may change due to their own or another Pokemon's moves and Abilities. This often is done in the form of *stat stages*, a sliding scale for stats that operates on a scale from +6 to -6. Additionally, the stats that can be affected by stat stages differ slightly from the stats that a Pokemon has before a battle. The stats with stages are:
- Attack
- Defense
- Sp. Atk
- Sp. Def
- Speed
- Accuracy
- Evasion

The stages of all a Pokemon's stats are set to 0 if they are withdrawn or affected by the move Haze. Critical hits ignore the negative stat stages of the Pokemon landing the critical hit. Depending on the stage, the affected Pokemon's stat will multiplied by the according fraction:

(For Attack, Defense, Sp. Atk, Sp. Def, Speed)

| Stage | Factor |
|-------|--------|
| -6    | 2/8    |
| -5    | 2/7    |
| -4    | 2/6    |
| -3    | 2/5    |
| -2    | 2/4    |
| -1    | 2/3    |
| +0    | 2/2    |
| +1    | 3/2    |
| +2    | 4/2    |
| +3    | 5/2    |
| +4    | 6/2    |
| +5    | 7/2    |
| +6    | 8/2    |

(For Accuracy)

| Stage | Factor  |
|-------|---------|
| -6    | 33/100  |
| -5    | 36/100  |
| -4    | 43/100  |
| -3    | 50/100  |
| -2    | 60/100  |
| -1    | 75/100  |
| +0    | 100/100 |
| +1    | 133/100 |
| +2    | 166/100 |
| +3    | 200/100 |
| +4    | 250/100 |
| +5    | 266/100 |
| +6    | 300/100 |

(For Evasion)

| Stage | Factor  |
|-------|---------|
| -6    | 300/100 |
| -5    | 266/100 |
| -4    | 250/100 |
| -3    | 200/100 |
| -2    | 166/100 |
| -1    | 133/100 |
| +0    | 100/100 |
| +1    | 75/100  |
| +2    | 60/100  |
| +3    | 50/100  |
| +4    | 43/100  |
| +5    | 36/100  |
| +6    | 33/100  |

When a move's effective accuracy is calculated, the accuracy of the user is multiplied by the evasion of the target, then multiplied by the accuracy value of the move to be used. The factor influneced by accuaracy and evasion is capped at 33/100 at the least or 300/100 at the most, however.

The critical hit rate also has stages, but it operates on a scale from 0 to 4 instead.

| Stage | Chance of critical hit |
|-------|------------------------|
| 0     | 1/16                   |
| +1    | 1/8                    |
| +2    | 1/4                    |
| +3    | 1/3                    |
| +4    | 1/2                    |

#### Weather Conditions

There are various types of weather that can occur due to the Abilities or moves of Pokemon. These types of weather can affect the battle:

- Clear skies: The absence of a weather condition.
- Harsh sunlight: Fire-type moves deal 50% more damage. Water-type moves deal 50% less damage. 
- Rain: Water-type moves deal 50% more damage. Fire-type moves deal 50% less damage.
- Sandstorm: At the end of each turn, Pokemon that do not have the Rock, Ground, or Steel types lose HP equal 1/16 of their maximum HP. (There are also various Abilities that prevent this damage.) The Special Defense of Rock-type Pokemon are increased by 50%. Halves the power of Solar Beam. 
- Hail: At the end of each turn, Pokemon that do not have the Ice-type lose HP equal to 1/16 of their maximum HP. (There are also various Abilities that prevent this damage.) Halves the power of Solar Beam.
- Fog: A rare weather condition that cannot be caused by a move or Ability. Causes the accuracy of moves to be modified by a factor of 3/5. Doubles the power of the move Weather Ball. Halves the power of Solar Beam. Moonlight, Synthesis, and Morning Sun recover 1/4 of the user's max HP.

### Knocking Out a Pokemon

A Pokemon is knocked out, or has the "Fainted" status condition if their current HP is 0. Upon knocking out a Pokemon, various changes to the opposing Pokemon occur in a battle against an NPC Trainer or a wild Pokemon:

- Gaining experience points: A Pokemon gains experience depending on the base experience yield of the Pokemon that it knocked out. The experience gained is computed by the following formula:
    - [[https://github.com/StevensSEC/pokemonbattlelib/blob/main/wiki/experience_delta_formula.png]]
    - *a* is 1 or 1.5. *a* is 1 if the Pokemon is battled in the wild, and 1.5 if the Pokemon has been caught by an NPC Trainer. 
    - *b* is the base experience yield of the fainted Pokemon's species. *b* ranges from 36 to 608. 
    - *e* is equal to 1 or 1.5. *e* is 1 if the Pokemon is not holding a Lucky Egg, else *e* is 1.5. 
    - *L* is the level of the Pokemon that was knocked out. 
    - *s* is a value between 1 and 10. *s* is equal to: 
        - If no Pokemon in the party is holding an Exp. Share: the number of Pokemon that have participated in the battle with the fainted Pokemon and did not faint themselves
            - If at least 1 Pokemon in the party is holding an Exp. Share: 
                - When calculating the experience gained by a Pokemon that participated and did not faint: twice the number of Pokemon that participated in the battle with the fainted Pokemon and did not faint themselves
                - When calculating the experience gained by a Pokemon holding an Exp. Share that did not participate in battle: twice the number of Pokemon holding an Exp. Share
    - *t* is equal 1 or 1.5. *t* is 1 if the Pokemon that participated in the battle and did not faint was caught by the Trainer using them. *t* is 1.5 if the Pokemon that participated in the battle and did not faint was gained in a domestic trade. 
    - *v* is 1. 

- Gaining effort values ('base points'): The defeated Pokemon causes all Pokemon that participated in its defeat and did not faint to gain effort values. This is determined by the species of Pokemon that was defeated. Pokemon with a combined total effort values of 510 cannot gain effort values. No effort values are added to a stat that has gained 255 effort values. 
- Leveling up: At certain total experience point thresholds, the Pokemon will level up. Where these thresholds exist depend on the growth type of the Pokemon. Here are the six growth types and their growth functions, where *n* is the level of the Pokemon:
    - Erratic
    [[https://github.com/StevensSEC/pokemonbattlelib/blob/main/wiki/erratic_formula.png]]
    - Fast
    [[https://github.com/StevensSEC/pokemonbattlelib/blob/main/wiki/fast_formula.png]]
    - Medium Fast
    [[https://github.com/StevensSEC/pokemonbattlelib/blob/main/wiki/medium_fast_formula.png]]
    - Medium Slow
    [[https://github.com/StevensSEC/pokemonbattlelib/blob/main/wiki/medium_slow_formula.png]]
    - Slow
    [[https://github.com/StevensSEC/pokemonbattlelib/blob/main/wiki/slow_formula.png]]
    - Fluctuating
    [[https://github.com/StevensSEC/pokemonbattlelib/blob/main/wiki/fluctuating_formula.png]]
- Learning moves: at certain levels, Pokemon will attempt to learn new moves in their learnset. Even if a Pokemon were to gain enough experience to level up multiple times, spanning across several moves in their learnset of moves, the Pokemon will have the opportunity to learn all moves they would have learned at each level.

### End of Battle

A battle ends if:
- A player Trainer runs away (from a wild Pokemon)
- One or all player Trainer forfeits (from a battle between multiple player Trainers)
- A Trainer has no Pokemon available to battle, as all of them have been knocked out and have 0 HP

At the end of a battle with an NPC Trainer, if the player Trainer won, the NPC Trainer gives the player Trainer some Poke Dollars. If the NPC Trainer or a wild Pokemon defeats a player Trainer, the player Trainer blacks out and loses an amount of Poke Dollars. If a player Trainer defeats another player Trainer, neither player loses or gains any Poke Dollars.

### Shift vs. Set

This is a setting that the player controls in the case of battling an NPC Trainer. If this option is set to "Shift", then upon defeating a Pokemon and gaining experience and effort values, and after potentially leveling up and learning new moves, the player will be prompted to switch their Pokemon without using up a turn. This is opposed to the "Set" option, in which the player is not provided this option. NPC Trainers are not afforded the option to switch upon causing a player's
Pokemon to faint.

In battles against a player Trainer, "Set" is the default and cannot be changed.

## Miscellaneous
### All Natures and the stats they affect
### Type effectiveness chart
### List of all Pokemon available in Gen IV
#### List of Pokemon whose base stats vary by Forme
### List of all moves available in Gen IV
#### List of moves that have no listed power
#### List of moves that have no listed accuracy
### What can affect the *other* factor in damage calculation
