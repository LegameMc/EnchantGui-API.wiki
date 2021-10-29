If you are using an economy plugin and it doesn't hook into Vault. Don't worry, there's another way to let the plugin uses your economy plugin.

## Tutorial

First, create a class. I will use `ExampleEconomy` for this tutorial, you can use any name you like. After that, implement `IEconomy` in the class you have just created.

```java

import com.gmail.legamemc.enchantgui.api.economy.IEconomy;

import java.util.UUID;

public class ExampleEconomy implements IEconomy {

    @Override
    public double getBalancce(UUID playerUUID) {
        return 0;
    }

    @Override
    public void withdraw(UUID playerUUID, double amount) {

    }
}
```

After implementing `IEconomy`, you should see 2 overrided method.

`getBalance(UUID)` is the method that will return the balance that player have.

`withdraw(UUID, double)` is the method that withdraw player's money. You just have to put your code inside both of the method.


After that, go back to your main class and add this code in `onEnable()`

```java

public class MyPlugin extends JavaPlugin {
    private EnchantGuiAPI enchantGuiAPI;

    @Override
    public void onEnable() {
        PluginManager pluginManager = getServer().getPluginManager();
        if(pluginManager.isPluginEnabled("EnchantGui")){
            enchantGuiAPI = (EnchantGuiAPI) pluginManager.getPlugin("EnchantGui");
        }
        
        enchantGuiAPI.setEconomy(new ExampleEconomy());
    }
}

```

Now you are done! EnchantGui plugin will use your economy plugin for the enchantment cost!
