There are 5 types of skills each plays a different role. This is mainly for battle purposes.

1. Melee - Closed ranged (1-3 tiles), non-CP moves
2. Special - Moves that use CP, deal more damage
3. Ranged - Long ranged (7-12), non-CP moves
4. Defence - Use to take less damage, ignore or reflect damage
5. Weapons - non-CP moves, that deal fixed damage but limited by quantity

### Defining skills

`Skill(name, skill_type, label, range, tech=0, chakra_cost=0, damage=0,  stun=False, duration=None, exp=0, unlock_exp=0, limbs=[])`

param             | description
------------------|-------------
name              | Name of the skill, this will display `battlebars` screen
skill_type        | `'melee', 'special', 'ranged', 'defence', 'weapon'`, explained above
label             | Name of attribute to give the `Player` object, if I call this `punch` then from the `Player` object can do `player.punch` to access this skill
range             | Tile range (see Tile Section)
tech              | This any extra damage to be added to the base damage. This increases the more the player uses the skill
chakra_cost       | Mainly for Special skills but can be used for others
damage            | How much damage will be dealt to the opponent, this depends on the opponent's defence
stun              | If stun is `True` then if this skill connects the opponent will not able to move this turn
duration          | For defensive skills, how long does a defensive skill last
exp               | Experience for the skill, once this reaches `unlock_exp` the skill can be used in battle
limbs             | Associate certain limbs with the skill, e.g. `[limb_left_leg, limb_right_leg]` will mean if both of those limbs are injured the player won't be able to perform that skill

### Skills and the battle system

TODO
