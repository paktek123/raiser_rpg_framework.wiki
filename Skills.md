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

Example:

`$ punching_flurry = Skill(name='Punching Flurry', skill_type='melee', label="punchingflurry", range=2, damage=20)`

Usage:

The `Skill` object API is explained below, these methods are normally run by doing e.g. `$ punching_flurry.set_to_default()`

- `set_to_default()` - used before unlocking a new skill, inactivate the skill, set skill `tech = 0`, set skill `exp = 0`
- `unlock(player)` - Takes `Player` object, runs `set_to_default()` and assigns the skill to the player
- `unusable_reason(player, enemy)` - returns the reason for why skill can't used during combat
- `is_usable(player, enemy)` - Returns `True` if the below method return `True`
- `has_quantity()` - Returns `True` if enough quantity, only applies to weapons
- `is_chakra_requirement_met(player)` - Returns `True` if player has enough chakra to perform the skill
- `is_within_range(player, enemy)` - Returns `True` if player in within range of the skill relative to the enemy
- `is_unlocked()` - Returns `True` if `exp == unlock_exp`
- `gain_exp(exp)` - Method used to gain `exp` for the particular skill, if `exp == unlock_exp` then is unlocked and can be used in combat
- `activate()` - set the `active` flag to `True` 
- `deactivate()` - set the `active` flag to `False`
- `action(player, enemy)` - Does sanity checking, makes sure player has enough chakra and limbs are not injured. Handles logic for stuns and dealing damage.
- `append_to_skill()` - used to append the `used` attribute by 1 for each turn
- `deal_damage(player, target, dialogue=True)` - handles the logic for how damage is dealt to the enemy/target
- `hit_successful(player, enemy)` - Return True if the skill action is successful, depends on enemy evasion and player `base_hit_rate`
- `stun_enemy(enemy)` - turns the `enemy.stunned` flag to `True`

### Skills and the battle system


