An iterator in its basic state does nothing more than just calculating the next slot position for an item. We can give
the iterator some parameters, like where to start, which direction to go and how many steps to take in total. Then we
can just use some methods inside the iterator to get the next slot position to set our item.
\
We have 2 types of iterators: `MenuIterator` and `ObjectIterator`. Let's take a look at the `MenuIterator` first.

# MenuIterator
The `MenuIterator` is like the basic state iterator.
\
\
To create a `MenuIterator` we can use one the following methods:
\
**Normal iterator**
\
*Could be used to create an iterator and set the items later using the iterator methods yourself.*
```java
MenuIterator menuIterator = MenuContents#createIterator(
    String id, // Id of the iterator
    MenuIteratorType type, // The direction of the iterator
    int startRow, // Row to start at (0 is the first row)
    int startColumn // Column to start at (0 is the first column)
);
```
**Simple iterator**
\
*Could be used to create an iterator when you already have all the information you need to initialize it.*
```java
MenuContents#createSimpleIterator(
    String id, // Id of the iterator
    MenuIteratorType type, // The direction of the iterator
    int startRow, // Row to start at (0 is the first row)
    int startColumn, // Column to start at (0 is the first column)
    List<MenuItem> items, // Items to fill the iterator with
    int... blacklisted // Slots to skip
);
```
**Pattern iterator**
\
*Could be used to create an iterator that follows the "path" of a pattern.*
\
*To learn more about patterns and how to create and register them, go to [patterns](Patterns).*
```java
MenuContents#createPatternIterator(
    MenuPattern pattern, // The pattern class
    List<MenuItems> items // Items to fill the iterator with
);
```
Or
```java
MenuContents#createPatternIterator(
    Class<? extends IteratorPattern> patternClass, // The iterator pattern class
    List<MenuItems> items // Items to fill the iterator with
);
```
Or
```java
MenuContents#createDirectionsPatternIterator(
    Class<? extends DirectionPattern> patternClass, // The directions pattern class
    List<MenuItems> items // Items to fill the iterator with
);
```

# ObjectIterator
The object iterator is a bit more advanced and quite unique. As the name suggests, it iterates over objects instead of
items. This gives us the ability to create iterators where we can add filters and sorters to. This is very useful when
we want to create a menu that displays a list of players, for example. We can then add a filter to only show players
that are in the same world as the player that had opened the menu and sort them by their name.
\
So let's bring that example to life.
\
```java
@Menu(
        title = "Players in same world",
        type = MenuType.CHEST_6_ROW
)
public final class PlayersInSameWorldMenu implements PlayerMenuProvider {

    @Override
    public void onLoad(@NotNull Player player, @NotNull MenuContents contents) {
        MenuObjectIterator<Player> iterator = contents.createObjectIterator(
                MenuIteratorType.HORIZONTAL, // The direction of the iterator
                0, // Row to start at (0 is the first row)
                0, // Column to start at (0 is the first column)
                Player.class, // The class of the objects we want to iterate over
                (onlinePlayer) -> { // The function that will be called for each object to create the item
                    // Here we create the item for each player, so we can get the player's head here
                    // set their name, etc.
                    return DisplayItem.of(new ItemStack(Material.PLAYER_HEAD));
                }
        );
        
        // Add sorter with priority 0, and sort by player name (alphabetically)
        iterator.sorter(0, Comparator.comparing(Player::getName));
        
        // Add filter with id "players_in_area", and filter out players that are not in the same world as the player
        iterator.filter("players_in_area", (onlinePlayer) -> onlinePlayer.getWorld().equals(player.getWorld()));
    }
}
```
\
Now we have created our iterator, where we create a nice head item for each player, sort them by their name and filter
out players that are not in the same world as the player that opened the menu.
\
The only thing left to do is to actually add the players (objects) to the iterator.
\
\
In this case we could use the easy way, which is to just add all online players to the iterator.
```java
// Add all online players to the iterator
for (Player onlinePlayer : Bukkit.getOnlinePlayers()) {
    iterator.add(onlinePlayer);
}
```
\
But imagine we have a heavy filter that takes a lot of time to process. Then we don't want to add all online players to
the iterator, because that would mean that the menu would take a lot of time to open. so instead we could just create
a batch and then add all players to the iterator and then end the batch. This way it will only process the filter once
instead of for every player added.
```java
// Create the batch
iterator.createBatch();

// Add all online players to the iterator
for (Player onlinePlayer : Bukkit.getOnlinePlayers()) {
    iterator.add(onlinePlayer);
}

// End the batch
iterator.endBatch();
```
\
Now we know how to use iterators we can take a look at the next item on the list; [patterns](Patterns).