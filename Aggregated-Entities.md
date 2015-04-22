Aggregated entities are variables that are used to keep track of certain entities.

Missions
--------
All missions need to appended to the `ALL_MISSIONS` variable. This will make them appear on the `village_missions` screen.

Example:

`$ ALL_MISSIONS += [test_mission_1, test_mission_2]`


Events
------
All events need to be appended to the `ALL_EVENTS` variable. After populating `ALL_EVENTS` the `populate_events()` function can be run to generate events on the calendar.

Example:

```
$ ALL_EVENTS += [e_weapon_discount, e_hospital_discount]
$ populate_events()
```

Villages
--------
All villages need to be appended to the `ALL_VILLAGES` variable. This is to return other villages for the `village_travel` screen.

Battles
-------
The `ALL_BATTLES` needs to only be appended if Raiser needs to be extended to support more than 3 battles in a battle mission.