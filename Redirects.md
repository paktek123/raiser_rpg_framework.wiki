In `labelhelpers.rpy` there is section dedicated to redirects. Redirects are a way of persisting context across `renpy.jump` by using the `CurrentSession` object as a store. This also gives us the extra head room to introduce intermediate logic such as advance time or check for certain events.

Here is the general flow of a redirect:

1. User is at screen
2. User clicks a button (to buy an item or to use a skill or to visit a location)
3. The `CurrentSession` object is populated with information usually related to the redirect e.g. the `skill_redirect` stores `main_player', `village` and `skill` in the `CurrentSession` object. These variables are set using `SetField` screen action in Ren'Py.
4. There is a `Jump` screen action to jump to the relevant redirect label. Redirects can be found here: https://github.com/paktek123/raiser_rpg_framework/blob/master/core/labelhelpers.rpy#L269
5. Redirect label handles the logic, if its a skill it will run `action` or `apply` depending if it is a defensive or offensive skill. If its an item then the player will buy the item, if its a mission then time will advance and mission will jump to the mission label.
6. Once the action has been taken, the redirect can go anywhere (by using `jump` or `call`). When buying items the redirect will go to back to the shop screen, during battle it will jump onto the `enemymove` label.

For village or location related events it is recommended to put event checks for `chance` events here. For example:

```
python:
    if is_event_active_today(e_jinchurri_attack, main_time) and e_jinchurri_attack.occurrence < 1:
        e_jinchurri_attack.occurrence += 1
        renpy.call(e_jinchurri_attack.label, current_session.main_player, current_session.village)
    else:
        e_jinchurri_attack.occurrence = 0
```
  