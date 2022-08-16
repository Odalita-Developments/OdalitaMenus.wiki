```java
set(SlotPos slotPos,  MenuItem item, boolean override);
```
```java
fillRow(int row,  MenuItem item);
```
```java
fillColumn(int column,  MenuItem item);
```
```java
fillRectangle(SlotPos fromPos,  SlotPos toPos,  MenuItem item);
```
```java
fillBorders(MenuItem item);
```
```java
fill(MenuItem item);
```
```java
setAsync(SlotPos slotPos,  MenuItem item, boolean override);
```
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
```java
registerPlaceableItemSlots(int... slots);
```
```java
removePlaceableItems(PlaceableItemsCloseAction action);
```
```java
pagination(String id, int itemsPerPage,  MenuIterator iterator);
```
```java
pagination(String id, int itemsPerPage);
```
```java
scrollable(String id, int showYAxis, int showXAxis);
```
```java
setPageSwitchUpdateItem(SlotPos slotPos,  PageUpdatableItem menuItem);
```
```java
InventoryContentsScheduler scheduler();
```
```java
cache(String key, T def);
```
```java
cache(String key);
```
```java
setCache(String key,  Object value);
```
```java
pruneCache(String key);
```
```java
setTitle(String title);
```
```java
closeInventory(Player player,  PlaceableItemsCloseAction action);
```
```java
getSearchQuery(String id);
```
