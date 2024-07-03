*  [What is multiply](#what-is-multiple)
*  [How to import other plugin's enchantments](#how-to-import-other-plugins-enchantments)
*  [Commands/Permissions](#commandspermissions)
* [API](https://github.com/LegameMc/EnchantGui-Wiki/wiki/Getting-started-with-API)
* [Default config.yml](https://github.com/LegameMc/EnchantGui-API/wiki/Default-config.yml)
* [Custom Model Data](https://github.com/LegameMc/EnchantGui-API/wiki/Custom-Item-Model-Data)
* [Level Editing](https://github.com/LegameMc/EnchantGui-API/wiki/Level-Editing)

### What is EnchantGui?

EnchantGui is a plugin that allow players to use money, level and lapis to enchant their item.

Supported Version:
- [x] 1.8.x
- [x] 1.9.x
- [x] 1.10.x
- [x] 1.11.x
- [x] 1.12.x
- [x] 1.13.x
- [x] 1.14.x
- [x] 1.15.x
- [x] 1.16.x
- [x] 1.17.x
- [x] 1.18.x
- [x] 1.19.x
- [x] 1.20.x
- [x] 1.21.x

## What is multiply

As you can see there's a option `multiply` in the enchantment's config. Example config:
```yaml
Enchantment: ARROW_FIRE
name: Flame
enable: true
multiply:
  enable: enable
  money: 0.5
  level: 2.0
  lapis: 1.0
blacklisted-items:
- ''
blacklisted-enchantments:
- ''
levels:
  '1':
    money: 1000.0
    level: 3
    lapis: 10
```
If a player has a bow with `Flame I`, and they want to enchant a new enchantment `Punch I` into their bow.
Normally `Punch I` will cost $1000, 3 levels and 10 lapis. But you have multiply enabled in your Flame enchantment's settings.
The cost for enchanting `Punch I` will be changed to:
>>>
Money: ($1000.0 * 0.5) + $1000 = $1500

Level: (3 * 2.0) + 3 = 9 levels

Lapis: (10 * 1.0) + 10 = 20 lapis
>>>
If `multiply` is enabled, the more enchantments the higher cost

## How to import other plugin's enchantments

Custom enchantments from other plugins can be detected and loaded by EnchantGui as long as they are registered on the server (not using lore). You will see more files are generated in the `enchantments` folder when it detects custom enchantment plugins.

List of known compatible custom enchantment plugins:
- [ExcellentEnchants](https://www.spigotmc.org/resources/excellentenchants.61693/)
- [EcoEnchants](https://www.spigotmc.org/resources/ecoenchants.79573/)



## Commands/Permissions

| command | permission | usage |
| ------- | ---------- | ----------- |
| /enchantgui reload | enchantgui.admin | Reload all enchantgui's config |
| /enchantgui info | enchantgui.admin | Show a list of imported enchantments + status [green = enable, red = disabled] |
| /enchantgui enable [enchantment] | enchantgui.admin | Enable an enchantment |
| /enchantgui disable [enchantment] | enchantgui.admin | Disable an enchantment |
| /enchant | enchantgui.command.enchant | Open enchant gui |
| /enchant [player] | enchantgui.command.enchant.others | Open enchant gui for a player |
| - | enchantgui.enchant | Open enchant gui on enchant table|
| - | enchantgui.enchanttable | Place an enchant table that can open enchant gui |
| - | enchantgui.enchantment.[enchantment] | have permission to enchant X enchantment
| - | enchantgui.enchantment.[enchantment].[level] | have permission to enchant X level of Y enchantment 
