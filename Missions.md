Missions are used to jump to certain labels mainly to progress the story or to unlock characters etc. Each mission is given a rank and are sorted based on that rank. On the `villagemap` screen these can be accessed under the `missions` location. There are 3 types of missions.

### Mission requirements

The player must be a certain level before they can perform the mission. This is configured here:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L172

By default D, C rank missions can be accessed by level 1 player, D rank by level 30 players etc.

### Label Mission

Label missions are used to `jump` to a particular label and advance time. In the below example, starting the mission will advance 6 in-game hours and then mission will start. The mission MUST be added to `ALL_MISSIONS` variable to show up in the `villagemissions` screen. Missions will be categorised by rank under the `mission` location. 

![Rank](https://github.com/paktek123/raiser_rpg_framework/blob/master/screenshots/screenshot4.png)

Example:

```
$ test_label_mission = LabelMission('Test Label Mission', 'mission_test_label', hours=6, rank='C')

$ ALL_MISSIONS += [test_label_mission]

label mission_test_label:
    "Mission start"
```

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/missions.rpy#L61

### Battle Mission

Please see https://github.com/paktek123/raiser_rpg_framework/wiki/Battles#team-battles-include-screens

### Basic Missions

These missions were designed to be very simple for beginners to ease them into the gameplay, they are low rank (rank D) and simply pass time, besides gaining exp and reward they hold no other purpose. Add to `ALL_MISSIONS` to show up in `villagemissions` screen. 

Example:

```
$ m_d1 = BasicMission('Farming', hours=12, rank='D')
$ ALL_MISSIONS += [m_d1]
```

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/missions.rpy#L38

### Notes on other missions

Missions are kept simple at the moment, there is code in `missions.rpy` for more possibilities but these are for future use. 

### Screens

https://github.com/paktek123/raiser_rpg_framework/wiki/Villages-and-Locations#village-missions