*  [What is multiply](#what-is-multiple)
*  [How to import other plugin's enchantments](#how-to-import-other-plugins-enchantments)
*  [Commands/Permissions](#commandspermissions)
* [Event](#event)
### What is EnchantGui?

EnchantGui is a plugin that allow you to use money, level and lapis to enchant your item.

Requirement:
- Vault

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

This feature is for above `EnchantGui 3.0.0`
Now the plugin can support other plugin's enchantment, BUT make sure those custom enchantment plugin are not using `lore` to make their enchantment. Make sure those enchantment plugin has a class that register their enchantment into the server. My plugin couldn't import those enchantment which are not getting registered into the server

It's very easy to import other plugin's enchantments.
1. Download custom enchantment plugin into your server
2. restart your server
3. Done

After doing these 3 step, you can see some new file inside the `enchantment` folder, feel free to edit them. 

List of custom enchantment plugins that register their enchantments into the server.
- [GoldenEnchant](https://www.spigotmc.org/resources/goldenenchants-1-13-1-14.61693/) [1.14+]
- [EnchantmentSolutions](https://www.spigotmc.org/resources/enchantment-solution.59556/) [1.13+]
- [EcoEnchants](https://www.spigotmc.org/resources/ecoenchants.79573/) [1.15+] [Premium]

**contact me if you find other enchantment plugin that does register their enchantment into the server!**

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
| - | enchantgui.enchantment.[enchantmentname] | have permission to enchant X enchantment
| - | enchantgui.enchantment.[enchantmentname].[level] | have permission to enchant X level of Y enchantment 

## Event

`PlayerEnchantItemEvent` will be called after player enchanting item from the gui

You can simply listen to the event by doing
```java
@EventHandler
public void onPlayerEnchant(PlayerEnchantItemEvent event){
    // The player who enchant the item
    Player player = event.getPlayer();
    ItemStack item = event.getItem();
    // The enchantment that player enchanted into the item
    Enchantment enchantment = event.getEnchantment();
    // The enchantment level player enchanted into the item
    int level = event.getLevel();
    // The cost player paid
    Cost cost = event.getCost();

    double moneyCost = cost.getMoney();
    int levelCost = cost.getLevel();
    int lapisCost = cost.getLapis();
    
    // Your code here..
}
```