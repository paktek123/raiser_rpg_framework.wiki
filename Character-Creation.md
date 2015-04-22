Raiser Engine provides basic Character Creation features. To use character creation modify this snippet to your needs:

```
####### CHARACTER CREATION ########

label allocate_points:
    
    if current_session.main_player.allocation_points > 0:
        call screen allocatepoints(current_session.main_player)
    else:
        hide screen explanation
        "Stats have been set, game is starting now."
        jump startgame
        
label reset_allocation_points:
    python:
        stats = ['strength', 'speed', 'evasion', 'defence', 'stamina', 'melee', 'special', 'ranged']
        for stat in stats:
            setattr(current_session.main_player, stat, 1)
        current_session.main_player.allocation_points = 10
    jump allocate_points
```

### Character creation screen

If the above label is called or jumped to then the `allocatepoints` screen in shown. It can be customized here:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L35