GameTime is the in-game timeline that is based on real time. Every action that the player takes advances time. For example you can spend the whole day training or performing a mission, shops will close around 18:00PM (configurable). Each year has 12 months, each month has 30 days and each day is 24 in-game hours. 

### Important

GameTime must be initialised as below otherwise Ren'Py will spew errors even if it is not used. Hours, day, month and year can be changed.

`$ main_time = GameTime(hour=9, day=1, month=1, year=2015)`

### Events

Running the `populate_events` method (https://github.com/paktek123/raiser_rpg_framework/blob/master/core/helpers.rpy#L109) injects the events into each day depending on the type of event (See Events section). 

For example if we want to make sure `Shops` close during the night, we can do something like this:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/labelhelpers.rpy#L396

### Methods

It is possible to advance time by calling the `advance_time` method.

Example:

`$ main_time.advance_time(minutes=30, hours=6, days=2, months=1, years=1)`

This will advance 30 mins, 6 hours, 2 days, 1 month and 1 year of in-game time.

- Calling `main_time.now()` will return the current time.
- Calling `main_time.dawn()` will change the time to between 1AM to 5AM
- Calling `main_time.morning()` will change the time to between 6AM to 11AM
- Calling `main_time.afternoon()` will change the time to between 12PM to 17PM
- Calling `main_time.evening()` will change the time to between 18PM to 20PM
- Calling `main_time.night()` will change the time to between 21PM to 00AM

The above will only modify the minutes and hour NOT the day.

### Code

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/gametime.rpy

### Screens

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/screens.rpy#L435