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

The `time_tag_show` helper is used to show an image based on time.