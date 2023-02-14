We have added a few simple providers to make a few things to your own preference, like colorizing the menu title,
cooldowns and default items. In the sections down below you can find the providers and how to use them.
\
\
Provider can be registered using the `ProvidersContainer` class. This class can be accessed by
using `OdalitaMenus#getProvidersContainer()`. In here you'll find a few methods to register the provider(s) you have
created yourself.

# Color provider

We have added a simple color provider to colorize the menu title.
\
To use this provider you need to create a class that implements the `ColorProvider` interface.
\
In this interface there is a method you have to override to colorize the menu title.
\
The default color provider looks like this:

```java
public final class ColorProcessor implements ColorProvider {

    @Override
    public @NotNull String handle(@NotNull String input) {
        return ChatColor.translateAlternateColorCodes('&', input);
    }
}
```

This provider as you can see does not support RGB by default, so if you have your own color provider or something like
that, you can use this provider.

# Cooldown provider

We also have added a cooldown provider to add a cooldown to certain functions, like switching pages in a pagination or
scrollable and loading a menu frame.
\
To use this provider you need to create a class that implements the `CooldownProvider` interface.
\
In this interface there are a few methods you have to override to add a cooldown to a certain function. You can
return `null` if you don't want a cooldown on the function.
\
The default cooldown provider looks like this:

```java
public final class CooldownProcessor implements CooldownProvider {

    @Override
    public Cooldown pageCooldown() {
        return Cooldown.of(250, TimeUnit.MILLISECONDS); // 250 milliseconds cooldown on switching pages
    }

    @Override
    public Cooldown scrollCooldown() {
        return Cooldown.of(500, TimeUnit.MILLISECONDS); // 500 milliseconds cooldown on scrolling pages
    }

    @Override
    public Cooldown frameLoadCooldown() {
        return Cooldown.of(500, TimeUnit.MILLISECONDS); // 500 milliseconds cooldown on loading a menu frame
    }
}
```

# Default item provider

We have also added a default item provider to create an ItemStack that will be used for items such as CloseItem,
BackItem, etc.
\
To use this provider you need to create a class that implements the `DefaultItemProvider` interface.
\
In this interface there are a few methods you can override to create your own default items.
\
The default item provider looks like this:

```java
public final class DefaultItemProcessor implements DefaultItemProvider {

    @Override
    public @NotNull ItemStack closeItem() { // Item that will be used for the CloseItem
        return InventoryUtils.createItemStack(Material.BARRIER, "&cClose");
    }

    @Override
    public @NotNull ItemStack backItem(@NotNull MenuProvider menuProvider) { // Item that will be used for the BackItem
        return InventoryUtils.createItemStack(Material.ARROW, "&cGo back");
    }

    @Override
    public @NotNull ItemStack nextPageItem(@NotNull Pagination pagination) { // Item that will be used for next PageItem
        return InventoryUtils.createItemStack(Material.ARROW, "&bNext page");
    }

    @Override
    public @NotNull ItemStack previousPageItem(@NotNull Pagination pagination) { // Item that will be used for previous PageItem
        return InventoryUtils.createItemStack(Material.ARROW, "&bPrevious page");
    }

    @Override
    public @NotNull ItemStack scrollUpItem(@NotNull Scrollable scrollable) { // Item that will be used for up ScrollItem
        return InventoryUtils.createItemStack(Material.ARROW, "&bScroll up");
    }

    @Override
    public @NotNull ItemStack scrollDownItem(@NotNull Scrollable scrollable) { // Item that will be used for down ScrollItem
        return InventoryUtils.createItemStack(Material.ARROW, "&bScroll down");
    }

    @Override
    public @NotNull ItemStack scrollLeftItem(@NotNull Scrollable scrollable) { // Item that will be used for left ScrollItem
        return InventoryUtils.createItemStack(Material.ARROW, "&bScroll left");
    }

    @Override
    public @NotNull ItemStack scrollRightItem(@NotNull Scrollable scrollable) { // Item that will be used for right ScrollItem
        return InventoryUtils.createItemStack(Material.ARROW, "&bScroll right");
    }
}
```