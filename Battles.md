Raiser RPG Framework has a built-in battle system. This can be easily substituted for any other battle system. To start a battle `call` the `fight` label.

### Fight Label

![fight screen](https://github.com/paktek123/raiser_rpg_framework/blob/master/screenshots/screenshot1.png)

`fight(player, enemy, tag_p=[], tag_e=[], stage=clearing, win_label='generic_win', lose_label='generic_lose', draw_label='generic_draw', fight_limit=20)`

parameter         | description
------------------|------------
player (required) |  takes a Player object (link to Player section), this will be what the user will control
enemy (required)  | takes a Player object, this will be the starting opponent
tag_p             | No tag partners by default, pass a list of Player objects
tag_e             | No tag partners by default, pass a list of Player objects
stage             | clearing stage by default, takes a Stage object (link to Stage section)
win_label         | label to jump to when player team wins (enemy team reaches 0 hp)
lose_label        | label to jump to when enemy team wins (player team reaches 0 hp)
draw_label        | if fight limit is exceeded jump to this label
fight_limit       |the number of turns or 'rounds' allowed in the fight. If limit is reached, jump to draw_label

### Example Usage

```
label mission_1:
    c_hero "Tutorial on how to fight"
    call fight(player=hero, enemy=sam, tag_p=[team_mate_1, team_mate_2], tag_e=[enemy_1, enemy_2], stage=clearing, win_label='mission_2', lose_label='mission_2', draw_label='mission_2', fight_limit=5)
```

### Code

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/labelhelpers.rpy#L12

# Team Battles (Include screens)

Raiser battle system also supports Team battles. Team Battles allow multiple fights to take place and the user can choose the battle field they want to place the team members. These can be used in scenarios where the user can manage who to face off against.

![Battle](https://github.com/paktek123/raiser_rpg_framework/blob/master/screenshots/screenshot2.png)

Example:

```
label battle_mission_1:
     $ m_infiltrate_hold_battle = BattleMission(name="Infiltrate Hold",  
                                                hours=6,  
                                                good_team=team_example, 
                                                battles={'1':[thug_1], '2':[thug_2], 'last':[sam]},  
                                                follow_on='battle_mission_finished',  
                                                all_battles=ALL_BATTLES) 
      
     $ m_infiltrate_hold_battle.do_mission(c_hero) 

label battle_mission_finished:
    "The story continues"
```

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/battle.rpy
https://github.com/paktek123/raiser_rpg_framework/blob/master/core/labelhelpers.rpy#L220
https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L53
https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L653

### Screens

Battle Prep screen: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L560
Skills screen: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L607
Items screen: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L636
Battle Menu: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L658
HUD: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L717
Move Menu (stage tiles): https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L805 