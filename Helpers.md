Helpers are functions that are used for common and repetitive tasks. There are 2 types of helpers in Raiser, python (functional) helpers and label helpers.

# Functional Helpers

### Loading images

Raiser already has built in logic to define images. The logic is as follows:

- Images put in the /backgrounds directory will be resized to 800, 600 (this can be changed), 4 versions will be generated each one for morning, afternoon, evening, night colours will be automatic. If a file named `building.jpg` is put in the /backgrounds directory, it will be defined as `building morning`, `building afternoon`, `building evening`, `building night`. It can be called in a label by doing `show building night`. Logic can be found below:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L24

- Images put in the /hudpics directory will be resized to (140, 150) (can be changed). For example an image in the /hudpics directory called `hero_hud.png` will be defined as `hero_hud`.

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L38

- Images put in the /tilepics directory will be resized 50,60 (can be changed). Images in /tilepics MUST be facing LEFT. For example an image in /tilepics directory called `hero_tile.png` will be defined as `hero_tile_l` and `hero_tile_r` (horizontally flipped).

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L45

### Time Tag Show

The `time_tag_show` helper is used to show an image based on time. If the in-game time is morning, afternoon, evening or night it will show the appropriate image in /backgrounds. For time based events this function is recommended.

Example:

`$ time_tag_show('building')`

Code: 

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L68

### Show village map

The `show_village_map(village, player)` helper function is used to display a village map and call the `villagemap` screen. It takes a village and player object as params. What it does:

- Removes any locations in current_session by setting `current_session.location = None`
- shows the `player_stats`, `stats_screen` and `time_screen`
- does a `time_tag_show` on `village.map`, displaying the map depending on time
- calls the `villagemap` screen

Example:

`$ show_village_map(village=middle_town, player=hero)`

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L81

### Start world events

The `start_world_events(background, follow_on_label)`, takes a string name of the image to display and the label (string) to go to once the events have ended. What this does is:

- Go through all the villages in `ALL_VILLAGES` (see constants section TODO)
- For each village object, show the `worldevents` screen
- Run `village.random_event()` (see village section TODO)
- Hide the `worldevents` screen
- Once gone through all village `jump` to `follow_on_label`

Example:

`$ start_world_events(background='town_map', follow_on_label='continue_label')`

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L98

### Populate events

The `populate_events()` helper function does not take any arguments. It is recommended to define all relevant events first then run this before the game starts. What it does:

- Goes though ALL_DAYS and ALL_EVENTS
- Populates `frequency`, `ranged`, `npc` and `chance` events into the relevant days.
- Events will now show up in the `calendar_screen`

Example:

```
ALL_EVENTS += [frequency_events, ranged_event, chance_event]
$ populate_events()
```

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L109

### Fight helpers

Fight helpers are internal battle system helper functions. These shouldn't need to be invoked directly. Will just write a summary of each one without too much detail.

- `highlight_position(player, enemy, stage)`, this helper is to show move projections, active tiles and manage player movement across the tiled area
- `show_player_at_pos(player, enemy, stage, tile, initial_movement=False)`, is to show the player's tilepic in their current position, basically turn the tile they are on red and show them on top.
- `hide_battle_screen(all=False)` is used to hide all battle screens and fight related screens
- `find_suitable_tag_partner(tag_e)`, is used to find the best partner for the enemy to tag depending on HP, Chakra
- `enemy_tag_move(enemy, player, tag_p, tag_e)`, is the actual tag move that the enemy does after finding a suitable partner to tag
- `enemy_pattern(enemy)` is used to weight certain skills over others, it is possible to give an enemy say 5 melee skills and 1 special skill but here you can tell them to use that melee skill more than the special skill. This can be passed by giving the `Player` object, `battle_ai` argument (see Player section TODO).
- `enemy_move_back(enemy, player, spaces=0)`, not used but it is move the enemy back the set number of spaces
- `enemy_use_item(enemy, player)`, if enemy hp below 30% or chakra below 20% use item to heal
- `enemy_move_around(enemy, player)`, used to move around the enemy
- `enemy_move(player, enemy, stage, tag_p, tag_e)`, all the logic for how the enemy AI should behave
- `player_bleed(target)`, if targets HP is below 30% there is a 60% chance of injury to a random limb
- `counter_move(player, enemy)`, function is run if the player is in `counter_state`
- `remove_all_skill_affects(player, enemy)`, used to make sure HP and Chakra does not fall below zero and defensive skills end in their set duration
- `end_match_teardown(player, enemy, match_result)`, as the name says
- `end_match(player, enemy, tag_p, tag_e, win_label, lose_label, draw_label)`, this is called at appropriate locations to check if the match has ended, then `jump` to the relevant label depending on outcome of the fight
- `get_tag_info(player, tag_p)`, used to determine the best match for the player's tag team

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L133

### Get Sensei Skill

The `get_sensei_skill(sensei, student)`, takes the sensei and student player objects as params. Returns and assigns a skill that the sensei knows but not the student otherwise return `None`. It is recommended to give the sensei more skills than the user. This concept comes from the relationship between Team 7 and Kakashi in Naruto.

Example:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/labelhelpers.rpy#L426

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L614

### Misc Helpers

- `get_player_by_name(name)`, returns Player object of a team member by name (string) from `current_session.team`
- `get_battle_by_id(id)`, returns Battle object of id (string) from `current_session.battles`
- `is_event_active_today`, https://github.com/paktek123/raiser_rpg_framework/wiki/Events#event-helpers
- `other_villages(village)`, see Villages section (TODO)

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L632

### Battle Helpers

These helpers are mainly used for Battles (consecutive fights), dealing with the drag logic. 

- `player_dragged(drags, drop)`, this handles the logic when a player tilepic is dragged on the marker, it is placed into the battle field. This is mainly based on http://www.renpy.org/doc/html/drag_drop.html
- `populate_battles(battles, follow_on)`, used to populate the next battle with `last` being the final battle
- `get_battle_from_label(label)`, takes the label (string) and returns the Battle object
- `battle_finished(battles)`, returns `{'outcome': 'loss', 'is_finished': False}` by default, changes depending if the enemy team has no HP left or if `battle.finished()` returns `True`

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L653

# Label Helpers

Label helpers are for built-in functionality for Raiser RPG features and also how the above Helpers interact with whats being shown on screen.

### Battle / Fight system internals

Fight labels are how the internals work for the Raiser battle system. These normally shouldn't need to be modified unless the look of the battle system needs to be changed or another battle system is being substituted in.

- `tag_partner`, this label is used to tag a partner, it checks if the partner is not un-taggable (HP > 0) then `call` the `fight` label with different parameters.
- `fight(*args)`, https://github.com/paktek123/raiser_rpg_framework/wiki/Battles#fight-label-show-diagram
- `initial_pos(player, enemy)`, when the `fight` starts put player at position 1 and enemy at position 12 (see Tiles section TODO)
- `remove_projections`, remove projections from tiles
- `generic_win`, `generic_lose`, `generic_draw`, `mission_report` are 4 labels that are created as default labels to jump to when the relevant outcome happens. These handle logic for training spars (+ team chemistry increases), exp gain for players and if a mission was successful and advancing of time. After the fight this takes the player back to `show_village_map` helper and `villagemap` screen. 
- `standby`, this label is run when the player presses the standby button. At the moment the player just regains chakra
- `enemymove`, the label counterpart to the enemy_move helper function. Handles logic for when the enemy is stunned, in counter state. Increments the battle_turn counter.

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/labelhelpers.rpy#L5

### Character Creation

See character creation section (TODO)

### Battle Label Helpers

See Battle section (TODO)

### Redirect Helpers

See Redirects section (TODO)

### Location Helpers

See locations section (TODO)