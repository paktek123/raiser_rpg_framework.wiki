Events are a way of defining time based events. There are 4 types of events that can be defined. Multiple events can take place on the same day. Once the event is created it needs to added to the `ALL_EVENTS` aggregate.

### Frequency Events

These events take place on the same day every month.

Example:

```
$ test_event = Event("Frequency Event", "FE", frequency=(1, 10))
$ ALL_EVENTS += [test_event]
```

In the above example, an event called "Frequency event" will take place every 1st and 10th of the month. This is perfect for certain scenarios such as weapon discounts or special exp gaining events.

Weapon and Item shop discounts are built into Raiser. An example can be found here:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L104

### Date range events

This event takes place only during a specified day and month range. 

Example:

`test_ranged_event = Event("Ranged Event", "RE", start=(15, 5), finish=(14, 7), label="ranged_event")`

In the above example, "Ranged Event" will take place from 15 May to 14 July every year. This is meant to be used for tournaments or possibly missions that are only available during a certain time in the year.

### Chance / Probability events

This event has a certain chance of happening every day.

Example:

`test_probability_event = Event("Probability Event", "???", chance=0.02, label="probability_event", occurrence=0)`

In the above example, "Probability Event" has a 2% chance happening every day. This for random events or unexpected events mainly to introduce randomness. In the context of Naruto it could be used for a jinchūriki attack on a village :)

### NPC events

Each Player object (https://github.com/paktek123/raiser_rpg_framework/wiki/Player,-Teams-and-Limbs) can be given interaction data. When the interaction is defined it generates events and will automatically try to jump to a label called 'test_player1'. The number should be incremented within the label.

Example:

```
interaction_data = {'frequency': (3, 8)}
test_player_events = LevelledPlayer(lvl=8, name="Test Player", skill_pool=TEST_SKILL_SET, character=test_player_character, hudpic="test_player_hud", tilepic="hero_1_tile_r", battle_ai=test_battle_ai, interaction=interaction_data)
```
Interaction takes any of the ranged, frequency or chance events above. Below are how they can be defined for a Player.

- Frequency: `{'frequency': (3, 8)}`
- Ranged: `{'start': (15, 5), 'finish': (17, 7)}`
- Chance: `{'chance': 0.05}`

NPC events will show up on the `villagemap` screen if they occur on a certain day.

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L394

Examples for NPC events can be found here:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/labelhelpers.rpy#L592

### Event Helpers

The `is_event_active_today(event, main_time)` can be used to find out if an event is active today. This will return `True` or `False`, which can then be used in conditional statements.

Example:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L644

### Label generation

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/player.rpy#L201

### Code

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/event.rpy

### Screens

Calendar: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L490
Calendar toggle: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L486
Location events: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L387