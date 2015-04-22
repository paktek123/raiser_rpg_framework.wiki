Villages are a collection of locations and have certain variables that can change. Each village can have a leader, they also have an army and wealth. To create a politically motivated story these can be manipulated. This idea of villages originated from Naruto where we have 5+ villages spread across the world map and after every week an update would be given about the wealth, army and control of the village. If certain conditions are met we could have spying happening, wars breaking out or villages being destroyed by unforeseen circumstances.

`Village(name, leader, marker_xpos, marker_ypos, map, wealth=100, army=1000, locations=None, village_tag='', mission_locations=1)`

Parameter              | Description
-----------------------|-------------
name                   | Name of the village
leader                 | Takes `Player` object, during `start_world_events()`, the `player.picname` will show
marker_xpos            | Xpos of marker on the world map for the village (mainly for screens)
marker_ypos            | Ypos of marker on the world map for the village (mainly for screens)
map                    | Background of the village, used in `show_village_map` helper function
wealth                 | Integer wealth of the village, can be changed by calling `random_wealth_event()`
army                   | Integer wealth of the army
locations              | List of locations e.g. `[hospital, home]`
village_tag            | Used to generate random location background images for missions
mission_locations      | Number of background images to generate

Example:

`$ middle_town = Village(id=1, name="Middle Town", leader=None, marker_xpos=0.40, marker_ypos=0.25, map="town_map_1", locations=BASE_LOCATIONS, village_tag="middle_town", mission_locations=2, wealth=50)`

Usage (methods)

These can be called by doing `middle_town.random_wealth_event()`.

- `random_mission_location()`, returns a random image name as string. For example if the `village_tag` is 'konoha' and `mission_locations` is 2. This would return either `konoha_1` or `konoha_2` which can then be used with `time_tag_show` helper to display the location during a mission or in a label.

- `random_wealth_event()`, decreases or increases `wealth`, `leader` of village says once of the dialogues stating the changes

- `random_event()`, calls `random_wealth_event()`, this is meant to be a function for more methods like `random_wealth_event()` e.g. `random_army_event()` 

Code

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/village.rpy#L15

### Location

`Location(name, label, xpos=None, ypos=None, background=None, events=[], map_pic_idle=None, map_pic_hover=None, npc=[], visits=0)`

Parameter              | Description
-----------------------|-------------
name                   | Name of the location
label                  | The label to jump to when clicked on during `villagemap` screen
xpos                   | For imagemaps or if want to display `imagebutton` in a certain xpos for screens (integer or float)
ypos                   | For imagemaps or if want to display `imagebutton` in a certain ypos for screens (integer of float)
background             | Expects a string, image name
events                 | Expects a list of events associated with the location. These can be run in `location_redirect`
map_pic_idle           | Idle image for `imagebutton` or imagemaps
map_pic_hover          | Idle image for `imagebutton` or imagemaps
npc                    | Expects list of `Player` objects
visits                 | Can be used to log statistics or discounts on 10th visit etc

Example

`$ l_hospital = Location(name='Hospital', label='village_hospital', events=[e_hospital_discount])`

Usage (Methods)

- `interact(player, village)`, calls `label` and passes `player` and `village` as arguments to the label

Code

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/village.rpy#L57

### Village Helpers

- `time_between_village(village1, village2)`, finds out the distance between the villages depending on xpos and ypos and sanitizes it into days. Used mainly in the `travel` location.

### Village and Location screens

