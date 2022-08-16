This interface is present in every default menu provider, this is the interface where all methods are present to set, add, fill, etc. items in the menu.

***

\
There are a few of the methods down below that contain a parameter with the type [SlotPos](InventoryContents#SlotPos), these methods have each 2 copies, one where you have to specify a `int row` and `int column`. And another where you have to specify a `int slot`. All three methods do exactly the same thing except you have the option to specify a different way of the slot position in the inventory.


\
The set method is as simple as you think, you set the given item on the given position in the menu.
```java
set(SlotPos slotPos,  MenuItem item, boolean override);
```

\
The add method will add an item on the first empty slot position in the inventory.
```java
add(@NotNull MenuItem item);
```

\
The firstEmptySlot will return a `SlotPos` with the first empty slot position in the inventory.
```java
Optional<SlotPos> firstEmptySlot();
```

\
The fillRow method will fill an entire row with the given items, you have to specify a row between 0-5, where 0 is the top layer.
```java
fillRow(int row,  MenuItem item);
```

\
The fillColumn method will fill an entire column with the given items, you have to specify a column between 0-8, where 0 is the left layer.
```java
fillColumn(int column,  MenuItem item);
```

\
The fillRectangle method will fill the outer layer between the given start and end slot positions with the given item.
```java
fillRectangle(SlotPos fromPos,  SlotPos toPos,  MenuItem item);
```

\
The fillBorders method will fill the outer layer of the inventory with the given item.
```java
fillBorders(MenuItem item);
```

\
The fill method will fill all empty slots remaining in the inventory with the given item.
```java
fill(MenuItem item);
```

\
The setAsync method is a method that works the same as the set method, except you can use this method to set an item after the menu has been initialized.
```java
setAsync(SlotPos slotPos,  MenuItem item, boolean override);
```

\
The following methods; setDisplay, setClickable, setUpdatable. Will do the same as the set method, but these methods will construct the MenuItem for you.
```java
setDisplay(SlotPos slotPos,  ItemStack itemStack);
```
```java
setDisplay(SlotPos slotPos,  Material material);
```
```java
setDisplay(SlotPos slotPos,  Material material,  String displayName);
```
```java
setClickable(SlotPos slotPos,  ItemStack itemStack,  Consumer< InventoryClickEvent> event);
```
```java
setClickable(SlotPos slotPos,  Material material,  Consumer< InventoryClickEvent> event);
```
```java
setClickable(SlotPos slotPos,  Material material,  String displayName,  Consumer< InventoryClickEvent> event);
```
```java
setUpdatable(SlotPos slotPos, Supplier< ItemStack> itemStack, Consumer< InventoryClickEvent> event);
```
```java
setUpdatable(SlotPos slotPos, Supplier< ItemStack> itemStack, Consumer< InventoryClickEvent> event, int time);
```

\
```java
createIterator(String iterator,  MenuIteratorType menuIteratorType, int startRow, int startColumn);
```
```java
createSimpleIterator(MenuIteratorType menuIteratorType, int startRow, int startColumn,
                     List<MenuItem> menuItems, int... blacklisted);
```
```java
createPatternIterator(Class<? extends IteratorPattern> clazz,  List< MenuItem> menuItems);
```
```java
createDirectionsPatternIterator(Class<? extends DirectionPattern> clazz,  List< MenuItem> menuItems);
```

\
The registerPlaceableItemSlots method is a method where you can specify an array of slot positions where players are able to put items from their own inventory in.
```java
registerPlaceableItemSlots(int... slots);
```

\
The removePlaceableItems method is a method where you can specify how the placeable items will be handled after closing the inventory.
```java
removePlaceableItems(PlaceableItemsCloseAction action);
```

\
The pagination method will open a builder to specify all needed information for the pagination you want to create.
```java
pagination(String id, int itemsPerPage,  MenuIterator iterator);
```
```java
pagination(String id, int itemsPerPage);
```

\
The scrollable method will open a builder to specify all needed inforamtion for the scrollable you want to create.
```java
scrollable(String id, int showYAxis, int showXAxis);
```

\
The setPageSwitchUpdateItem method is a method where you can set an item on a slot position that will update every time a player changes from page,
this only applies to pagination and scrollable.
```java
setPageSwitchUpdateItem(SlotPos slotPos,  PageUpdatableItem menuItem);
```

\
This will open the scheduler interface to create simple tasks.
```java
InventoryContentsScheduler scheduler();
```

\
The cache methods is a simple caching system with keys and values that you can use inside a MenuTask for example.
```java
cache(String key, T def);
```
```java
cache(String key);
```

This method will set a new caching value in the cache.
```java
setCache(String key,  Object value);
```

This method will prune the value of the given key.
```java
pruneCache(String key);
```

\
The setTitle method is a method that will change the title of the current inventory without opening a completley new inventory.
```java
setTitle(String title);
```

\
The closeInventory method will close the inventory and handle the placeable items how you specified it.
```java
closeInventory(Player player,  PlaceableItemsCloseAction action);
```

\
The getSearchQuery method will give the result of a registered search id. This works with the SearchItem item.
```java
String getSearchQuery(String id);
```


\
# SlotPos
The SlotPos type we talked about earlier is nothing more than an class that contains the row and column you specify.
We choose to use this type of syntax for selecting our inventory positions becuase it allowed for mutiple aproaches which would result in the same results.

The class contains 4 different methods which you can see down below.
***

This function allowes you to create a SlotPos Variable based on the row and column you provide.
```java
public static SlotPos of(int row, int column);
```

This function does pretty much the same as the one above. The only difference in this one is here you'll have to provide the complete slot such as `40`
```java
public static SlotPos of(int slot);
```

This function is inteded to be used in other types of inventories such as `Droppers` therefor you'll have the parameters height and width because those types of inventories differ from the usual `6x9` size.
```java
public static SlotPos of(int height, int width, int row, int column);
```

The function here is the same as above except for the entire slot difference. So you'll have to provide an complete integer such as `40`.
```java
public static SlotPos of(int height, int width, int slot);
```