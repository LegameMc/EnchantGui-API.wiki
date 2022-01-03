- [Create new level](#create-new-level)
- [Remove a level](#create-new-level)

## Create new level

Creating a new level is very easy. All you have to is copy, paste and edit.

For example we have a Sharpness enchantment here (The file name is `DAMAGE_ALL.yml`)

```yml
config-version: '2.1'
Enchantment: DAMAGE_ALL
name: Sharpness
enable: true
multiply:
  enable: false
  money: 0.1
  level: 0.1
  lapis: 0.1
  exp: 0.1
blacklisted-items: []
blacklisted-enchantments: []
ignore-conflict:
- DAMAGE_UNDEAD
- DAMAGE_ARTHROPODS
ignore-item-conflict: []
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

To add a new level, Level 6 of Sharpness, we can just copy the level 5, paste it, and change the number to 6

For example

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

Now you can start editing the price for the new level. 

After editing the price, save the file and use the command `/enchantgui reload`, the new level will be displayed in the gui

## Remove a level

Want to skip some levels? For example Level 1, the next level will be Level 5? The plugin also support this kind of leveling 

Here we will use Sharpness as example (The file name is `DAMAGE_ALL.yml`)

```yaml
config-version: '2.1'
Enchantment: DAMAGE_ALL
name: Sharpness
enable: true
multiply:
  enable: false
  money: 0.1
  level: 0.1
  lapis: 0.1
  exp: 0.1
blacklisted-items: []
blacklisted-enchantments: []
ignore-conflict:
- DAMAGE_UNDEAD
- DAMAGE_ARTHROPODS
ignore-item-conflict: []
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

To remove a level, just simply delete the level from the file. For example we are removing Level 2, 3 and 4.

```yml
config-version: '2.1'
Enchantment: DAMAGE_ALL
name: Sharpness
enable: true
multiply:
  enable: false
  money: 0.1
  level: 0.1
  lapis: 0.1
  exp: 0.1
blacklisted-items: []
blacklisted-enchantments: []
ignore-conflict:
- DAMAGE_UNDEAD
- DAMAGE_ARTHROPODS
ignore-item-conflict: []
levels:
  '1': # Level 1
    money: 1000.0
    level: 3
    exp: 0
    lapis: 10
    minimum_level: 2
  '5': # Level 5
    money: 5000
    level: 5
    exp: 0
    lapis: 9
    minimum_level: 6
```

Save the file and reload by using `/enchantgui reload` command.

After player enchant `Sharpness I`, the next level will be `Sharpness V`