Shops are a way of displaying items and weapons on sale. A `Shop` is NOT a `Location` but a `Shop` can be bound to a `Location`. Binding a `Shop` to a `Location` simply refers to making use of the `Shop` object in whatever label or screen the `Location` jumps to.

`Shop(name, background=None, keeper=None, items=[])`

param         | description
--------------|-------------
name          | name of the shop
background    | takes a string, name of an already defined image in /backgrounds directory. If `None` then will show nothing
keeper        | takes `Player` object, can be used to display the shop owner
items         | takes a list of items (`ShopItem` or `Weapon`) to sell in the shop, e.g. `[i_heal_paste, i_chakra_paste]`

Example:

```
$ hospital_shop = Shop(name="Hospital", items=[i_heal_paste, i_chakra_paste])
$ weapon_shop = Shop(name="Weapons", items=[w_kunai])
```

Usage (Methods):

- `half_prices()`, half the prices of all items in the shop
- `double_prices()`, double the prices of all items in the shop

### Shop Items

`ShopItem(name, price, role='heal', health=0, chakra=0, quantity=0)`

param         | description
--------------|-------------
name          | name of the item, displays of `hospitalshop` screen
price         | price of the item, takes an integer
health        | health points to heal upon use
chakra        | chakra points to heal upon use
quantity      | depletes when item is consumed, item cannot be used when 0

Example:

`$ i_heal_paste = ShopItem("Heal Paste", price=300, health=30)`

Usage (Methods)

- `consume(player)`, takes a `Player` object, heals HP or CP or both
- `half_price()`, half the price of the item
- `double_price()`, double the price of the item

### Screens

https://github.com/paktek123/raiser_rpg_framework/wiki/Villages-and-Locations#hospital-shop
