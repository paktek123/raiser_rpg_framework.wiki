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
range             | Tile range (see [Tiles](https://github.com/paktek123/raiser_rpg_framework/wiki/Stages-and-Tiles#tiles))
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

### Weapons

Weapons are a sub-class of `Skill` and has the same methods as above.

`Weapon(name, price, range, chakra_cost,  damage=0, stun=False, duration=None, element=None, tech=0, quantity=1, image=None)`

param             | description
------------------|-------------
name              | Name of the skill, this will display `battlebars` screen
price             | integer, price of the weapon in `Shop`
range             | Tile range of the weapon
chakra_cost       | Chakra needed to perform the skill
damage            | Damage dealt by the skill
stun              | Enemy will miss 1 turn if stunned
duration          | turns the skill lasts for
element           | BETA feature, can be used to inflict extra damage, can be used to separate weapons, e.g. fire sword, electric sword
tech              | Increases with each use
quantity          | Will decrease by 1 when the skill is used
image             | image to display when going to `Shop`

Example:

`$ w_kunai = Weapon(name='Kunai', price=50, range=3, chakra_cost=10, damage=30)`

Usage:

`Weapon` has the same methods as `Skill`. Below are the additional methods:

- `half_price()`, half the price of the weapon
- `double_price()`, double the price of the weapon

### Skills and battle mechanics

When a player performs a skill this is what happens in the background:

- `skill.action(player, enemy)` is called
- This checks if the hit is successful. The algorithm is `player.base_hit_rate + self.tech - (enemy.evasion * enemy.speed)`
- If the skill is successful then the damage algorithm is `damage = (self.damage - target.defence) + self.tech`

### Defensive skills

There are only 5 types of defensive skills. Inside the `deal_damage(player, target)` method there is certain logic that modifies the damage done to the `target`.

- If `damagereduction` is active on the `target` then damage is reduced by 10% of their HP
- If `chakradefence` is active on the `target` then damage is reduced by 10% of their chakra
- If `dampen` is active on the `player` then the `player` deals 50% less damage
- If `reflect` is active on the `target` then attack is reflected directly to the `player`
- If `ignore` is active on the `target` then `target` takes 0 damage

### Skill Helpers

- `check_active_skill(player, skillname)`, takes a `Player` and `Skill` (or `Weapon`) object, return `True` if the skill has `active` flag set to `True`

### Code

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/skill.rpy#L7
https://github.com/paktek123/raiser_rpg_framework/blob/master/core/skill.rpy#L192