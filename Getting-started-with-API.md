## Introduction
This API is still in its early stages, please create an issue at [here](https://github.com/LegameMc/EnchantGui-Wiki/issues) if you have any suggestions or find any problems.

## Import the API

[![](https://jitpack.io/v/LegameMc/EnchantGui-API.svg)](https://jitpack.io/#LegameMc/EnchantGui-API)

Import with jar: [EnchantGui-API.jar](https://github.com/LegameMc/EnchantGui-API/releases/tag/1.0)

<br>

Import with Maven:

Replace `{VERSION}` with the number of the latest version
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.LegameMc</groupId>
    <artifactId>EnchantGui-API</artifactId>
    <version>{VERSION}</version>
</dependency>
```

Import with Gradle:

Replace `{VERSION}` with the number of the latest version
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
dependencies {
    implementation 'com.github.LegameMc:EnchantGui-API:{VERSION}'
}
```

## Getting API instance

```java
import com.gmail.legamemc.enchantgui.api.EnchantGuiAPI;
import org.bukkit.plugin.PluginManager;
import org.bukkit.plugin.java.JavaPlugin;

public class MyPlugin extends JavaPlugin {
    private EnchantGuiAPI enchantGuiAPI;
    
    @Override
    public void onEnable() {

        PluginManager pluginManager = getServer().getPluginManager();
        if(pluginManager.isPluginEnabled("EnchantGui")){
            enchantGuiAPI = (EnchantGuiAPI) pluginManager.getPlugin("EnchantGui");
        }

    }

}
```

## Edit plugin.yml
Don't forget to add `EnchantGui` into your `softdepend` or `depend` in your plugin.yml!

Example:
```yml
name: MyPlugin
main: com.gmail.legamemc.myplugin.MyPlugin
version: 1.0.0
author: Legamemc
# depend or softdepend, it depends on what you want
softdepend:
  - EnchantGui
```