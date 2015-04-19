Raiser RPG Framework has a built-in battle system. This can be easily substituted for any other battle system. To start a battle call the `fight` label.

### Fight Label (show diagram)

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

    