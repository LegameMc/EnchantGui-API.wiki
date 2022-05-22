This is a tutorial of how to add custom economy or items as enchanting price into EnchantGui

If you have not imported EnchantGui's API into your project yet, check [this](https://github.com/LegameMc/EnchantGui-API/wiki/Getting-started-with-API) out

## Tutorial

First, create a class. I will use `IronEconomy` for this tutorial, you can use any name you like. After that, implement `IEconomy` in the class you have just created.

```java

import com.gmail.legamemc.enchantgui.api.economy.IEconomy;

import java.util.UUID;

public class IronEconomy implements IEconomy {

    @Override
    public Plugin getPlugin() {
        return null;
    }

    @Override
    public String getIdentity() {
        return null;
    }

    @Override
    public String getName() {
        return null;
    }

    @Override
    public double getBalance(Player player) {
        return 0;
    }

    @Override
    public void withdraw(Player player, double amount) {

    }
}
```

After implementing `IEconomy`, you should see some method are created.

`getPlugin()` returns the your plugin's main class

`getIdentity()` This will be used for plugin to recognize the economy type while reading enchantment's file. Will explain later

`getName()` Used to replace the placeholder `{NAME}` in `Not-Enough-Custom-Economy` message in config.yml.

`getBalance(Player)` is the method that will return the balance that player have.

`withdraw(Player, double)` is the method that withdraw player's money.




## Setting up class

For my `IronEconomy`, I want the plugin to charge iron ingot from players when they enchant their item

This is the class I have done
```java
import com.gmail.legamemc.enchantgui.EnchantGui;
import com.gmail.legamemc.enchantgui.api.economy.IEconomy;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.Inventory;
import org.bukkit.inventory.ItemStack;
import org.bukkit.plugin.Plugin;

public class IronEconomy implements IEconomy {

    @Override
    public Plugin getPlugin() {
        // Replace this to your plugin's main class
        return MyPlugin.getInstance();
    }

    @Override
    public String getIdentity() {
        return "iron";
    }

    @Override
    public String getName() {
        return "Iron Ingot";
    }

    @Override
    public double getBalance(Player player) {
        Inventory inventory = player.getInventory();

        int amount = 0;
        for(ItemStack itemStack : inventory){
            if(itemStack == null) continue;
            if(itemStack.getType().equals(Material.IRON_INGOT)){
                amount += itemStack.getAmount();
            }
        }
        return amount;
    }

    @Override
    public void withdraw(Player player, double amount) {
        Inventory inventory = player.getInventory();

        // The amount of iron ingot that has already taken
        int takenAmount = 0;
        // Loop through the inventory
        for(int x = 0; x < 36; x++){
            if(takenAmount >= amount) break;

            ItemStack itemStack = inventory.getItem(x);
            // If the slot is empty
            if(itemStack == null) continue;
            // If the item is not iron ingot
            if(!itemStack.getType().equals(Material.IRON_INGOT)) continue;

            // Calculate the remain amount that is needed
            int needed = (int) (amount - takenAmount);
            
            int itemAmount = itemStack.getAmount();

            if(needed >= itemStack.getAmount()){
                inventory.setItem(x, null);
            }else{
                itemStack.setAmount(itemAmount - needed);
            }

            takenAmount += itemAmount;
        }
    }
}
```

## Registering Economy

Go back to the main class and register the economy class we have just created

```java

public class MyPlugin extends JavaPlugin {
    prvate static MyPlugin instance;

    private EnchantGuiAPI enchantGuiAPI;

    @Override
    public void onEnable() {
        instance = this;
        PluginManager pluginManager = getServer().getPluginManager();

        // Check if EnchantGui is enabled
        if(pluginManager.isPluginEnabled("EnchantGui")){
            // Get the instance of the API
            enchantGuiAPI = (EnchantGuiAPI) pluginManager.getPlugin("EnchantGui");
            // Register economy
            enchantGuiAPI.registerEconomy(this, new IronEconomy()); // <---- Here
        }
        
       
    }

    public static MyPlugin getInstance() {
        return instance;
    }

}

```
Now add the plugin to the server and restart the server.

After restarting, type `/enchantgui info`, if your economy's identity does not show up in the list, you might forgot to register the economy.

![](https://imgur.com/4aWEIZh.png)

If it is in the list, you can go to your enchantment's file and start setting up the enchantments' levels.

## Using custom economy for enchantment's cost
Add the identity you set for your economy to the level you want. It is fine if you didn't set for other levels, it will return 0 as default.

For example:
```yml
levels:
  '1':
    money: 1000.0
    level: 3
    exp: 0
    lapis: 10
    minimum_level: 1
  '2':
    money: 2000
    level: 2
    exp: 0
    lapis: 3
    # My iron economy
    iron: 10 
    minimum_level: 2
  '3':
    money: 3000
    level: 3
    exp: 0
    lapis: 5
    minimum_level: 2
```

To show the cost player needs and the balance player have in the `EnchantmentSelectorGU.yml`. Use the placeholder listed below
```
{<identity>} : returns the balance required
{PLAYER_<identity>} : returns the balance player has
{PLAYER_<identity>_FORMATTED} : returned the balance player has in formatted form
```
Note: make sure they are Uppercased

For example of this tutorial:
```yml
  enchantments-lore:
    - '&6Cost: &a${MONEY} + {LEVEL} level + {EXP} exp + {IRON} iron ingots'
    - '&6Minimum Level: {MINIMUM_LEVEL}'
    - ''
    - '&6Current Money: &f{PLAYER_MONEY}'
    - '&6Current Level: &f{PLAYER_LEVEL}'
    - '&6Current Exp: &f{PLAYER_EXP}'
    - '&6Current Iron: &f{PLAYER_IRON}'
```

After that, `/enchantgui reload` to reload all the configs. Now you should see the plugin starts using your economy.

![](https://imgur.com/kBVAZxL.png)
![](https://imgur.com/j9Mc99o.png)
![](https://imgur.com/qVdTnIo.png)

If you have any question, feel free to open an [issue](https://github.com/LegameMc/EnchantGui-API/issues), or join the [discord server](https://discord.com/invite/FJ5Q4uN)