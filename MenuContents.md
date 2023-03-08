This interface is present in every default menu provider, this is the interface where all methods are present to set,
add, fill, etc. items in the menu.

***
\
Starting off with a few methods to redirect to different interfaces.
\
\
The scheduler method will redirect you to the menu scheduler to run some tasks with a delay, a period and a certain
amount of times. More info about the scheduler can be found [here](MenuContents#scheduler).

```java
MenuContentsScheduler scheduler();
```

The events method will redirect you to the interface where you can register some event actions. More info about the
events can be found [here](MenuContents#events).

```java
MenuContentsEvents events();
```

\
There are a few of the methods down below that contain a parameter with the type [SlotPos](MenuContents#SlotPos),
these methods have each 2 copies, one where you have to specify a `int row` and `int column`. And another where you have
to specify a `int slot`. All three methods do exactly the same thing except you have the option to specify a different
way of the slot position in the inventory.
\
Also note that some of these methods have the *optional* parameter `boolean override`, if this parameter is false and
there is already an item present on the given slot position, this item will not be set and will remain the item it
already was. By default, this parameter is set to `true`.

\
The set method is as simple as you think, you set the given item on the given position in the menu.

```java
set(SlotPos slotPos,MenuItem item,boolean override);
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
The isEmpty method can be used to check if a slot position is empty.

```java
boolean isEmpty(SlotPos slotPos);
```

\
The fillRow method will fill an entire row with the given items, you have to specify a row between 0-5, where 0 is the
top layer.

```java
fillRow(int row,MenuItem item);
```

\
The fillColumn method will fill an entire column with the given items, you have to specify a column between 0-8, where 0
is the left layer.

```java
fillColumn(int column,MenuItem item);
```

\
The fillRectangle method will fill the outer layer between the given start and end slot positions with the given item.

```java
fillRectangle(SlotPos fromPos,SlotPos toPos,MenuItem item);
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
The setAsync method is a method that works the same as the set method, except you can use this method to set an item
after the menu has been initialized.

```java
setAsync(SlotPos slotPos,MenuItem item,boolean override);
```

\
Refreshable items can be used to manually update an item in the inventory.

```java
setRefreshable(SlotPos slotPos,Supplier<MenuItem> item,boolean override);
```

The refresh item methods will only update items that are set as refreshable or are updatable according to
MenuItem#isUpdatable to force update the item.

```java
refreshItem(SlotPos slotPos);
```

```java
refreshItems(SlotPos...slotPosses);
```

```java
refreshItems(int...slots);
```

\
The following methods; setDisplay, setClickable, setUpdatable. Will do the same as the set method, but these methods
will construct the MenuItem for you.

```java
setDisplay(SlotPos slotPos,ItemStack itemStack);
```

```java
setDisplay(SlotPos slotPos,Material material);
```

```java
setDisplay(SlotPos slotPos,Material material,String displayName);
```

```java
setClickable(SlotPos slotPos,ItemStack itemStack,Consumer<InventoryClickEvent> event);
```

```java
setClickable(SlotPos slotPos,Material material,Consumer<InventoryClickEvent> event);
```

```java
setClickable(SlotPos slotPos,Material material,String displayName,Consumer<InventoryClickEvent> event);
```

```java
setUpdatable(SlotPos slotPos,Supplier<ItemStack> itemStack,Consumer<InventoryClickEvent> event);
```

```java
setUpdatable(SlotPos slotPos,Supplier<ItemStack> itemStack,Consumer<InventoryClickEvent> event,int time);
```

\
Learn more about iterators [here](Iterators).

```java
createIterator(String iterator,MenuIteratorType menuIteratorType,int startRow,int startColumn);
```

```java
createSimpleIterator(MenuIteratorType menuIteratorType,int startRow,int startColumn,
        List<MenuItem> menuItems,int...blacklisted);
```

```java
createPatternIterator(Class<?extends IteratorPattern> clazz,List<MenuItem> menuItems);
```

```java
createDirectionsPatternIterator(Class<?extends DirectionPattern> clazz,List<MenuItem> menuItems);
```

\
Learn more about placeable items [here](PlaceableItems).

The registerPlaceableItemSlots method is a method where you can specify an array of slot positions where players are
able to put items from their own inventory in.

```java
registerPlaceableItemSlots(int...slots);
```

If you want to add default placeable items or something like that, you can use this method to add items to a placeable
item slot.

```java
setForcedPlaceableItem(SlotPos slotPos,ItemStack itemStack);
```

The removePlaceableItems method is a method where you can specify how the placeable items will be handled after closing
the inventory.

```java
placeableItemsCloseAction(PlaceableItemsCloseAction action);
```

```java
Optional<SlotPos> firstEmptyPlaceableItemSlot();
```

```java
Map<Integer, ItemStack> getPlaceableItems();
```

\
Learn more about pagination [here](Pagination).
\
The pagination method will open a builder to specify all needed information for the pagination you want to create.

```java
pagination(String id,int itemsPerPage,MenuIterator iterator);
```

```java
pagination(String id,int itemsPerPage);
```

\
Learn more about scrollable [here](Scrollable).
\
The scrollable method will open a builder to specify all needed inforamtion for the scrollable you want to create.

```java
scrollable(String id,int showYAxis,int showXAxis);
```

\
The setPageSwitchUpdateItem method is a method where you can set an item on a slot position that will update every time
a player changes from page,
this only applies to pagination and scrollable.

```java
setPageSwitchUpdateItem(SlotPos slotPos,PageUpdatableItem menuItem);
```

\
__Experimental__ Learn more about frames [here](Frames).

```java
registerFrame(String id,SlotPos slotPos,Class<?extends MenuFrameProvider> frame);
```

```java
boolean loadFrame(String id,Object...arguments);
```

```java
unloadFrame(String id);
```

```java
registerFrameOverlaySlots(SlotPos...slots);
```

```java
registerFrameOverlaySlots(int...slots);
```

```java
String loadedFrameId();
```

\
The cache methods is a simple caching system with keys and values that you can use inside a MenuTask for example.

```java
cache(String key,T def);
```

```java
cache(String key);
```

This method will set a new caching value in the cache.

```java
setCache(String key,Object value);
```

This method will prune the value of the given key.

```java
pruneCache(String key);
```

Change or set the global cache key.

```java
setGlobalCacheKey(String key);
```

\
The setTitle method is a method that will change the title of the current inventory without opening a completely new
inventory.

```java
setTitle(String title);
```

\
The setMenuType method is a method that will change the type of the current inventory, this is currently only possible
before the player has opened the inventory, so this can't be used in the scheduler or asynchronously.

```java
setMenuType(MenuType menuType);
```

\
The closeInventory method will close the inventory and handle the placeable items how you specified it.

```java
closeInventory(Player player,PlaceableItemsCloseAction action);
```

\
Get the max rows and columns of this menu.

```java
int maxRows();
```

```java
int maxColumns();
```

# Items

The items are the most important part, this is where you'll define what type of item you want to use.
\
Alle items inherit from the `MenuItem` class.
\
The following items are available by default:

- `DisplayItem`
    - *This item is used ot just display an ItemStack in the inventory, no click events, no updates, etc*
- `ClickableItem`
    - *This item works the same as DisplayItem except here you have to specify a click handler*
- `UpdatableItem`
    - *This item is a little more advanced, you have to specify a supplier to supply an ItemStack with data that can be
      updated, it also provides the option to add a click handler, and you can specify the interval in ticks*
- `BackItem`
    - *This item will need a MenuProvider as parameter to go back to, you can specify an item or use the
      DefaultItemProvider to create an ItemStack for all back items*
- `CloseItem`
    - *This item will close the menu on click for the player, you can specify an item or use the DefaultItemProvider to
      create an ItemStack for all close items*
- `OpenMenuItem`
    - *This item will need a MenuProvider as parameter to open, you have to specify an ItemStack*
- `PageItem`
    - *This item has 2 options, you can either create a next or previous item where you have to specify the pagination
      instance, and you can specify an item or use the DefaultItemProvider to create an ItemStack for all previous/next
      page items*
- `ScrollItem`
    - *This item has 4 options, you can either create a up, down, left or right item where you have to specify the
      scrollable instance, and you can specify an item or use the DefaultItemProvider to create an ItemStack for all
      up/down/left/right scroll items*

The `MenuItem` class is public, this means you can create your own items if you want to.
\
You'll learn more about how to use the items by looking at the examples in the project.

# SlotPos

The SlotPos type we talked about earlier is nothing more than a class that contains the row and column you specify.
We choose to use this type of syntax for selecting our inventory positions because it allowed for mutiple aproaches
which would result in the same results.

The class contains 4 different methods which you can see down below.
***

This function allowes you to create a SlotPos variable based on the row and column you provide.

```java
public static SlotPos of(int row,int column);
```

This function does pretty much the same as the one above. The only difference in this one is here you'll have to provide
the complete slot such as `40`

```java
public static SlotPos of(int slot);
```

This function is inteded to be used in other types of inventories such as `Droppers` therefor you'll have the parameters
height and width because those types of inventories differ from the usual `6x9` size.

```java
public static SlotPos of(int height,int width,int row,int column);
```

The function here is the same as above except for the entire slot difference. So you'll have to provide an complete
integer such as `40`.

```java
public static SlotPos of(int height,int width,int slot);
```

\
**(Note)** The row, column and slot parameters always start at `0`.

# Scheduler

The scheduler is a simple scheduler that allows you to create tasks that will be executed at a certain interval.
\
This interface contains the following methods:
\
\
`id` is the identifier of the task
\
`runnable` is the runnable that will be executed
\
`ticksDelay` is the delay in ticks before the task will be executed (only available in delay methods)
\
`ticksPeriod` is the interval in ticks between each execution
\
`runTimes` is the amount of times the task should be executed, specify 0 for infinite (optional)

```java
MenuTask delay(String id,Runnable runnable,int ticksDelay,int ticksPeriod,int runTimes)
```

```java
MenuTask delay(String id,Runnable runnable,int ticksDelay,int ticksPeriod);
```

```java
MenuTask delay(String id,Runnable runnable,int ticksDelay);
```

```java
MenuTask schedule(String id,Runnable runnable,int ticksPeriod,int runTimes);
```

```java
MenuTask schedule(String id,Runnable runnable,int ticksPeriod);
```

```java
boolean isRunning(String id);
```

```java
cancel(String id);
```

# Events

There are a few events you can listen to, to create your own actions.

When a player clicks on a placeable item slot.
```java
void onPlaceableItemClick(@NotNull PlaceableItemClickAction action);
```

When a player drags items in all placeable item slots.
```java
void onPlaceableItemDrag(@NotNull PlaceableItemDragAction action);
```

When a player clicks in their own inventory.
```java
void onPlayerInventoryClick(@NotNull Consumer<@NotNull InventoryClickEvent> eventConsumer);
```