Menu providers are the key to creating a menu, without the provider, no menu.
\
All menu providers inherit from the `MenuProvider` interface. By default, there are two providers; `GlobalMenuProvider`
and `PlayerMenuProvider`.
\
\
The `GlobalMenuProvider` is used to create a menu that is not bound to a player, and is accessible to all players, it's
the same for everyone, only the click event on clickable items can be different per player.
\
The `PlayerMenuProvider` is used to create a menu that is bound to a player, this is the provider where you can set data
per player, e.g. an item with personal information like their name, their rank, etc.
\
\
**GlobalMenuProvider**

```java

@Menu(
        title = "Global menu"
)
public final class GlobalMenu implements GlobalMenuProvider {

    @Override
    public void onLoad(@NotNull InventoryContents inventoryContents) {
        // Fill global menu with black stained glass panes
        inventoryContents.fill(DisplayItem.of(new ItemStack(Material.BLACK_STAINED_GLASS_PANE)));
    }
}
```

\
**PlayerMenuProvider**

```java

@Menu(
        title = "Player menu"
)
public final class PlayerMenu implements PlayerMenuProvider {

    @Override
    public void onLoad(@NotNull Player player, @NotNull InventoryContents inventoryContents) {
        // Fill player menu with black stained glass panes
        inventoryContents.fill(DisplayItem.of(new ItemStack(Material.BLACK_STAINED_GLASS_PANE)));

        // Set an item on slot 4 with the player's name
        inventoryContents.setDisplay(4, Material.BOOK, player.getName());
    }
}
```

\
You can also create your own menu provider, by using the `MenuProvider` interface, we will take a look at this in the
section [Custom](MenuProviders#Custom).

Now we know a little more about the providers, but there is one thing you still need to know if you want to create
custom menu providers.
\
Let's take a look at the next section [Loader](MenuProviders#Loader) to get more information about this.

# Loader

As mentioned above this section is only relevant if you want to create your own menu provider, or if you want to know
more about the background of menu providers.
\
\
Menu providers have their own way of initializing the menu to set the items. This method is called from the loader.
\
This loader is an interface called `MenuProviderLoader` and there is one default implementation of this for the default
menu providers.
\
\
If you create or use a menu provider without a loader registered, it will throw the IllegalStateException.
\
\
So how do we use this loader? Well, it's very simple, the loader has one method;
```java
public interface MenuProviderLoader<P extends MenuProvider> {

    void load(@NotNull P provider, @NotNull Player player, @NotNull InventoryContents inventoryContents);
}
```
This method needs an implementation for a specific menu provider.
\
\
The default loader looks like this:
```java 
static <P extends MenuProvider> MenuProviderLoader<P> defaultLoader() {
    return (provider, player, contents) -> {
        if (provider instanceof PlayerMenuProvider playerMenuProvider) {
            playerMenuProvider.onLoad(player, contents);
        } else if (provider instanceof GlobalMenuProvider globalMenuProvider) {
            globalMenuProvider.onLoad(contents);
        } else {
            throw new IllegalStateException("Unknown provider type: " + provider.getClass().getName());
        }
    };
}
```
\
Registering a loader can be done like this:
```java
public final class TestPlugin extends JavaPlugin {
    
    private OdalitaMenus odalitaMenus;

    @Override
    public void onEnable() {
        odalitaMenus = OdalitaMenus.createInstance(this);
        
        // Call the registerProviderLoader method on the OdalitaMenus instance with the provider interface class and your custom loader.
        odalitaMenus.registerProviderLoader(MyCustomProviderInterface.class, new MyCustomProviderLoader());
    }
}
```
So in order to use your own menu provider, you need to create a loader for it, and register it.
\
In section [Custom](MenuProviders#custom) we will take a look at how to create a custom provider and loader.

# Custom

You can also create your own menu provider, by using the `MenuProvider` interface, but in order to use your custom
provider, you need to register a menu provider loader. So let's create a custom provider.
\
The custom menu provider **always** needs to be an interface, and it needs to extend the `MenuProvider` interface.

```java
public interface MyCustomMenuProvider extends MenuProvider {

    void loadMyMenu(@NotNull Player player, @NotNull MyCustomPlayer myCustomPlayer, @NotNull InventoryContents inventoryContents);
}
```
Now we have our custom provider, but we still need to create a loader for it, so let's do that.
```java
public final class MyCustomMenuProviderLoader implements MenuProviderLoader<MyCustomMenuProvider> {
    
    @Override
    public void load(@NotNull MyCustomMenuProvider provider, @NotNull Player player, @NotNull InventoryContents inventoryContents) {
        // Get the custom player data
        MyCustomPlayer myCustomPlayer = MyCustomPlayer.get(player);
        
        // Call the custom method on the provider
        provider.loadMyMenu(player, myCustomPlayer, inventoryContents);
    }
}
```
Now we have our custom provider and loader, but we still need to register them.
```java
public final class TestPlugin extends JavaPlugin {
    
    private OdalitaMenus odalitaMenus;

    @Override
    public void onEnable() {
        odalitaMenus = OdalitaMenus.createInstance(this);
        
        // Register the loader
        odalitaMenus.registerProviderLoader(MyCustomMenuProvider.class, new MyCustomMenuProviderLoader());
    }
}
```

Now we can create a menu with our custom provider like this:
```java
@Menu(
        title = "My custom menu"
)
public final class MyCustomTestMenu implements MyCustomMenuProvider {
    
    @Override
    public void loadMyMenu(@NotNull Player player, @NotNull MyCustomPlayer myCustomPlayer, @NotNull InventoryContents inventoryContents) {
        // Fill the menu with black stained glass panes
        inventoryContents.fill(DisplayItem.of(new ItemStack(Material.BLACK_STAINED_GLASS_PANE)));
        
        // Set an item on slot 4 with the player's name
        inventoryContents.setDisplay(4, Material.BOOK, player.getName());
        
        // Set an item on slot 13 with the custom player's rank
        inventoryContents.setDisplay(13, Material.PAPER, myCustomPlayer.getRank().getFormattedDisplayName());
    }
}
```

Now we have our menu with our custom menu provider, so let's open it for a player.
```java
public final class TestPlugin extends JavaPlugin {
    
    private OdalitaMenus odalitaMenus;

    @Override
    public void onEnable() {
        odalitaMenus = OdalitaMenus.createInstance(this);
        
        // Register the loader
        odalitaMenus.registerProviderLoader(MyCustomMenuProvider.class, new MyCustomMenuProviderLoader());
    }
    
    public void openCustomMenu(Player player) {
        this.odalitaMenus.openMenu(new MyCustomTestMenu(), player);
    }
}
```

\
**(Note)** You don't need to register the loader, you can also use the loader like this, but with this you always need to specify the loader:
```java
this.odalitaMenus.openMenu(new MyCustomTestMenu(), player, new MyCustomMenuProviderLoader());
```