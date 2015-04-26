The CurrentSession object is used to persist context across a `jump`. This is best illustrated with an example:

For example:

```
label example_1(param1, param2):
    "[param1] [param2]"
    jump example_2

label example_2:
   "[param1] [param2]"
   return
```
Running this will show the value of param1 and param2 on screen, then we will proceed to `jump` to example_2 and we will lose the values of param1 and param2. Unfortunately Ren'Py does not support the `call` statement in screen actions but it does support `Jump`. This is why the following will work:

```
label example_1(param1, param2):
    "[param1] [param2]"
    $ current_session.param1 = param1
    $ current_session.param2 = param2
    jump example_2

label example_2:
   "[current_session.param1] [current_session.param2]"
   return
```

The CurrentSession object is used to store data about fight, battles, location, village and player information. Feel free to use this object to store anything that is not too memory heavy. Please see the redirects section: https://github.com/paktek123/raiser_rpg_framework/wiki/Redirects

### Code

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/current_session.rpy


 