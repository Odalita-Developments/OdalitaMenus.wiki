We have added support for multiple menu types (inventory types), here is a list of all types:
- ANVIL
- BEACON
- BLAST_FURNACE
- BREWING
- CARTOGRAPHY
- CHEST_1_ROW
- CHEST_2_ROW
- CHEST_3_ROW
- CHEST_4_ROW
- CHEST_5_ROW
- CHEST_6_ROW
- CRAFTING
- ENCHANTING
- FURNACE
- GRINDSTONE
- HOPPER
- LECTERN
- LOOM
- SMITHING
- SMOKER
- STONE_CUTTER
- WINDOW_3X3

These types can be used by adding the type to the annotation as follow:
```java
@Menu(
        title = "Test Chest 6 Row Menu",
        type = MenuType.CHEST_6_ROW // This is where we define the menu type, it can be accessed by the enum MenuType
)
public final class TestChestSixRowMenu implements GlobalMenuProvider {
    
    @Override
    public void onLoad(@NotNull InventoryContents inventoryContents) {
    }
}
```

**(Note)** Please note that all types, except for the chest types, are currently experimental and may not work as expected.

Now we know what menu types are available and how we can use them, let's take a deeper look at the [inventory contents](InventoryContents).