Players are what users can control in the battle system, village maps and location screen. They have many properties and components.

### Player

`Player` is the base class for `LevelledPlayer`. It is recommended to use `LevelledPlayer` instead.

### LevelledPlayer

Use this class to define players. It is the child class for `Player` and generates stats based on the level. The different attributes and images will be placed in the battle screens as below:

https://github.com/paktek123/raiser_rpg_framework/wiki/Battles#fight-label

`LevelledPlayer(lvl, name='Thug', picname="hero_tile_r", character=None, tilepic="hero_tile_r", hudpic='hero_hud', skill_pool=[], special_tags=[], home_village=None, tile=None, battle_ai=[], interaction={}, weapons=[])`

Parameter                | Description
-------------------------|-------------
lvl                      | This is the level of the player. Stats are auto generated based on this level.
name                     | Name of the `Player` object, NOT the character name
picname                  | Name of image used during `start_world_events` helper (see Helpers)
character                | The `Character` object for the player
tilepic                  | The image for the player to display on the stage tiles, can be _r or _l, https://github.com/paktek123/raiser_rpg_framework/wiki/Battles
hudpic                   | The image to be displayed during the battle screen, https://github.com/paktek123/raiser_rpg_framework/wiki/Battles
skill_pool               | A list of skills the player can use, these show up in the relevant sections, determined by `skill_type`
special_tags             | Can be used to boost certain stats e.g. passing `['speed', 'strength']` will add between 6 to 10 points to that attribute. Note passing `['strength', 'strength']` will add 12 to 20 points.
home_village             | Takes `Village` object, used to return
tile                     | Starting tile for the player on the battle stage
battle_ai                | Takes a list of weights for a skill in the `skill_pool` param, e.g. `['d', 'd', 's']` means enemy will use a defensive skill 2/3rd of the time during battle
interaction              | https://github.com/paktek123/raiser_rpg_framework/wiki/Events#npc-events
weapons                  | Takes a list of `Weapon` objects

Example:

`$ hero = LevelledPlayer(lvl=8, name="Hero", skill_pool=SKILL_SET_1, character=c_hero, hudpic="hero_hud", tilepic="hero_1_tile_r")`

Usage:

The `Player` object has many methods that can be used. Generally these methods can be used by doing `hero.method_name(args)` e.g. `player.full_heal()`

- `full_heal()`, fully heals HP and Chakra and heals all injuries to limbs
- `generate_events_for_interaction()`, run this populate events if `interaction` is set AFTER defining the object
- `heal_all_injuries()`, heal all injuries to limbs
- `get_injury_bill()`, returns a tuple `(price, stay_days)`, both integers
- `injure_limb(limb)`, injure the limb object
- `increase_limbs_severity(injured_limbs)`, increase the injury severity of limbs e.g. `[player.head, player.torso]`
- `get_limbs()`, return a player's limbs
- `get_injured_limbs()`, return a player's injured limbs
- `buy_item(item)`, returns `player.items`
- `remove_item(item)`, removes an item from inventory
- `get_item(item)`, get the item from inventory (`self.items`)
- `has_item(item)`, returns `True` or `False`
- `buy_weapon(weapon)`, returns `player.weapons`
- `remove_weapon(weapon)`, removes an weapon from inventory
- `get_weapon(weapon)`, get the weapon from inventory (`self.weapons`)
- `has_weapon(weapon)`, returns `True` or `False`
- `set_sensei()`, if player is member of team, sets the sensei for the player
- `is_injured()`, if any limb is injured return `True`
- `injury_chance(chance=0.00)`, pass the chance param for the player to have a chance of injuring a random limb
- `increase_hp(health)`, use to heal HP
- `increase_chakra(chakra)`, use to heal chakra
- `increase_bond(bond)`, increase bond with other characters, max limit is 100
- `gain_exp(exp)`, use to give the player experience, `level_up` is called within
- `get_skill(name)`, get skill by name
- `remove_skill_by_name(name)`, remove a skill by name
- `assign_skill(skill)`, use to assign a new skill to player
- `apply_skill(skill)`, used to apply defensive skills
- `check_active_skill(skill)`, return `True` if skill is currently active
- `active_defensive_skill()`, returns `True` if any skill is active
- `fix_stats()`, used to make sure HP or CP don't go below 0

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/player.rpy#L449

### Limbs

Each player has 6 limbs or body parts that can possibly be injured during combat. These are `head`, `torso`, `left_arm`, `right_arm`, `left_leg` and `right_leg`. These can be accessed by doing `player.head`. These are assigned when the `LevelledPlayer` class is initialised.

Usage (methods)

- `injure()`, increases the `injury_severity` by 1
- `rest(days)`, takes an integer decreases `injury_severity` depending on how many days rested
- `heal_injury(full=True)`, fully heal the limb

Limbs can be rested by visiting the hospital location (built into Raiser).

### Team

`Team(name, sensei=None, members=[], chemistry=0)`

Parameter                | Description
-------------------------|-------------
name                     | Name of the team
sensei                   | Sensei of the team, expects a `Player` object
members                  | Expects a list of `Player` objects e.g. `[naruto, sasuke, sakura]`
chemistry                | Default value is 0, can be used for certain events

Example:

`$ team_example = Team(name="Example Team", members=[hero, team_member_1, team_member_2])`

Usage (methods)

- `add_member(member)`, expects `Player` object, adds the member to the team
- `remove_member(member)`, expects `Player` object, removes a member from the team
- `increase_chemistry(exp)`, expects integer
- `decrease_chemistry(exp)`, expects integer

Teams are mainly used for the training location and battle missions (https://github.com/paktek123/raiser_rpg_framework/wiki/Battles#team-battles-include-screens)

### Screens

Player stats: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L439
Player stats toggle: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L482