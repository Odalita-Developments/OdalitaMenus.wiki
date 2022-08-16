## Initializing scrollable
The initialization of a scrollable is through [InventoryContents](https://github.com/TryDev07/TriteMenus/wiki/InventoryContents), where you can use the method `InventoryContents#scrollable`, this method will create open a builder interface with the following:

**Single scrollable**
```java
Scrollable scrollable = InventoryContents#scrollable(String id, int showYAxis, int showXAxis) // Give this scrollable an id, the amount of rows it will show on the y axis and the amount of columns on the x axis
    .items(List<MenuItem> items) // A list of default items (Optional)
    .single(int startRow, int startColumn) // Mark this scrollable will be a single type scrollable, starting at the slot positions given.
    .horizontally(); // Use either horizontally or vertically to define the direction of this scrollable
    .vertically();
```
_Real example:_
```java
List<MenuItem> items = List.of(
    DisplayItem.of(new ItemStack(Material.CHEST)),
    DisplayItem.of(new ItemStack(Material.ANVIL))
);

Scrollable scrollable = inventoryContents.scrollable("example", 5, 9)
    .items(items)
    .single(0, 1)
    .horizontally();
```