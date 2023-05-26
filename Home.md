# Bienvenue dans le wiki de LangAPI !


## Initialiser l'api

Après avoir importé l'api, importez dans votre classe principale LangAPI :
```java
import org.bukkit.plugin.java.JavaPlugin;

public final class LangTest extends JavaPlugin {

    private static LangAPI langAPI;

    @Override
    public void onEnable() {
        // Plugin startup logic

        this.langAPI = new LangAPI(this);
    }

    @Override
    public void onDisable() {
        // Plugin shutdown logic
    }
    
    public static LangAPI getLangAPI() {
        return langAPI;
    }

}
```