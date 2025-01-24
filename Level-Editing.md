## Adding new enchantment level

Adding a new level is simple! Just follow these steps:

Let’s take the sharpness.yml file as an example. This file defines the settings for the Sharpness enchantment.

```yml
name: Sharpness
enable: true
display_item:
  material: ENCHANTED_BOOK
  data: 0
multiply:
  enable: false
  money: 0.1
  level: 0.1
  lapis: 0.1
  exp: 0.1

blacklisted-items: []

blacklisted-enchantments: []

ignore-conflict:
- sharpness
- impaling
- smite
- bane_of_arthropods

ignore-item-conflict: []

level-limit: []

levels:
  '1':
    money: 1000.0
    level: 3
    exp: 0
    lapis: 10
    minimum_level: 2
  '2':
    money: 2000
    level: 2
    exp: 0
    lapis: 3
    minimum_level: 0
  '3':
    money: 3000
    level: 3
    exp: 0
    lapis: 5
    minimum_level: 2
  '4':
    money: 4000
    level: 4
    exp: 0
    lapis: 7
    minimum_level: 4
  '5':
    money: 5000
    level: 5
    exp: 0
    lapis: 9
    minimum_level: 6
```

To add a new level, copy & paste the previous level section and change the number from `5` to `6`

```yml
  '5':
    money: 5000
    level: 5
    exp: 0
    lapis: 9
    minimum_level: 6
  '6': # Level 6
    money: 5000
    level: 5
    exp: 0
    lapis: 9
    minimum_level: 6
```

After adjusting the price or making any other edits, remember to:

1. Save the file to ensure your changes are stored.
2. Run the command `/enchantgui reload` to apply the new level in-game.