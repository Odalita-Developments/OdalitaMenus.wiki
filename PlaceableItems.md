Placeable items are registered slots inside the menu where players are allowed to set items from their inventory.
\
These items could be set by pickup it up and moving it to the slot, or by using shift click, or by dragging.
\
But where could we use this for you might ask?

\
Well for this wiki page let's use a custom crafting table as an example.
\
Therefore we need at least 9 slots inside the inventory to place items to match a recipe.
\
![crafting table](images/crafting_table_layout.png)

\
Now that we have created our crafting table layout, players still can't put items inside the slots.
\
And that's where the placeable items come into play. We can register the slots inside the inventory as placeable items.
\
By using [MenuContents#registerPlaceableItemSlots](MenuContents).

\
So our code would look something like this at the moment:
```java
@Menu(
        title = "Crafting Table",
        type = MenuType.CHEST_6_ROW
)
public final class CraftingTableMenu implements PlayerMenuProvider {

    // All slots inside the crafting grid
    private static final int[] CRAFTING_GRID_SLOTS = {
            10, 11, 12,
            19, 20, 21,
            28, 29, 30
    };

    @Override
    public void onLoad(@NotNull Player player, @NotNull MenuContents contents) {
        // Fill entire inventory with black stained glass pane
        contents.fill(DisplayItem.of(ItemBuilder.of(Material.BLACK_STAINED_GLASS_PANE, "&0").build()));

        // Clear crafting grid slots
        for (int craftingGridSlot : CRAFTING_GRID_SLOTS) {
            contents.clear(craftingGridSlot);
        }
        
        // Clear result slot
        contents.clear(25);
        
        // For this code example I'll use an arrow, since the screenshot above uses private code to get the head.
        contents.setDisplay(23, ItemBuilder.of(Material.ARROW).build());

        // Register placeable item close action to return, so that the items are returned to the player's inventory
        // when closing the menu. And register the crafting grid slots as placeable items.
        contents.placeableItemsCloseAction(PlaceableItemsCloseAction.RETURN);
        contents.registerPlaceableItemSlots(CRAFTING_GRID_SLOTS);

        // Set close item in the bottom center
        contents.set(49, CloseItem.get());
    }
}
```

\
Now only two things are missing, we need to match recipes from the crafting grid and we need to display the result if a
recipe matches.
\
Let's start with the recipe matching, for this we need to use events, so that we can listen to when a player places an
item inside a placeable item slot.
\
These events can be found in [MenuContents#events](MenuContents#events).
\
So we can add the following code inside our `onLoad` method:
```java
contents.events().onPlaceableItemShiftClick((slots, addedItem, event) -> {
    this.matchRecipe(contents);
    return true;
});

contents.events().onPlaceableItemClick((slot, event) -> {
    this.matchRecipe(contents);
    return true;
});

contents.events().onPlaceableItemDrag((slots, event) -> {
    this.matchRecipe(contents);
    return true;
});
```
\
And outside the `onLoad` method we want to add the private `matchRecipe` method:
```java
private void matchRecipe(MenuContents contents) {
    ItemStack[][] matrix = new ItemStack[3][3];

    // Get all placed items from the crafting grid
    for (int craftingGridSlot : CRAFTING_GRID_SLOTS) {
        ItemStack itemStack = contents.getPlaceableItems().get(craftingGridSlot);
        if (itemStack == null || itemStack.getType().isAir()) continue;

        int row = (craftingGridSlot - 10) / 9;
        int column = (craftingGridSlot - 10) % 9;

        matrix[row][column] = itemStack;
    }

    Recipe recipe = /* ... match recipe logic */;
    if (recipe == null) {
        // No recipe found
        // TODO do something when no recipe found
        return;
    }

    // TODO do something with the recipe
}
```
\
Now that we listen to the events and that we can match recipes, we need to display the result.
\
We could do this using a refreshable item and the cache. So let's add the following code inside our `onLoad` method:

```java
contents.setRefreshable(25, () -> {
    // Get result from cache, if present set clickable item, otherwise set barrier display item
    ItemStack result = contents.cache("RESULT", null);
    if (result == null) {
        return DisplayItem.of(ItemBuilder.of(Material.BARRIER, "&cRecipe required")
                .lore(
                        "&7Add the items for a valid recipe",
                        "&7in the crafting grid to the left."
                )
                .build()
        );
    } else {
        return ClickableItem.of(result, (event) -> {
            // Do something when clicking the result, for example add it to the player's inventory, or set it on their
            // cursor
        });
    }
});
```
\
Now that we have our result item, we need to update our matchRecipe method to set the result in the cache.
```java
private void matchRecipe(MenuContents contents) {
    /* ... previous code */

    Recipe recipe = /* ... match recipe logic */;
    if (recipe == null) {
        // No recipe found
        
        // We can now replace the TODO here with the following code:
        contents.cache("RESULT", null);
        contents.refreshItem(25);
        // Clear the result cache and refresh the result item
        
        return;
    }

    // We can now replace the TODO here with the following code:
    contents.cache("RESULT", recipe.getResult());
    contents.refreshItem(25);
    // Set the result in the cache and refresh the result item
}
```
\
And that's it, we now have our custom crafting table menu using placeable items.

<details>
  <summary>All together</summary>

```java
@Menu(
    title = "Crafting Table",
    type = MenuType.CHEST_6_ROW
)
public final class CraftingTableMenu implements PlayerMenuProvider {

    // All slots inside the crafting grid
    private static final int[] CRAFTING_GRID_SLOTS = {
            10, 11, 12,
            19, 20, 21,
            28, 29, 30
    };

    @Override
    public void onLoad(@NotNull Player player, @NotNull MenuContents contents) {
        // Fill entire inventory with black stained glass pane
        contents.fill(DisplayItem.of(ItemBuilder.of(Material.BLACK_STAINED_GLASS_PANE, "&0").build()));

        // Clear crafting grid slots
        for (int craftingGridSlot : CRAFTING_GRID_SLOTS) {
            contents.clear(craftingGridSlot);
        }
        
        // Clear result slot
        contents.clear(25);
        
        // For this code example I'll use an arrow, since the screenshot above uses private code to get the head.
        contents.setDisplay(23, ItemBuilder.of(Material.ARROW).build());

        // Register placeable item close action to return, so that the items are returned to the player's inventory
        // when closing the menu. And register the crafting grid slots as placeable items.
        contents.placeableItemsCloseAction(PlaceableItemsCloseAction.RETURN);
        contents.registerPlaceableItemSlots(CRAFTING_GRID_SLOTS);
        
        // Listen to placeable item events
        contents.events().onPlaceableItemShiftClick((slots, addedItem, event) -> {
            this.matchRecipe(contents);
            return true;
        });
        
        contents.events().onPlaceableItemClick((slot, event) -> {
            this.matchRecipe(contents);
            return true;
        });
        
        contents.events().onPlaceableItemDrag((slots, event) -> {
            this.matchRecipe(contents);
            return true;
        });
        
        contents.setRefreshable(25, () -> {
            // Get result from cache, if present set clickable item, otherwise set barrier display item
            ItemStack result = contents.cache("RESULT", null);
            if (result == null) {
                return DisplayItem.of(ItemBuilder.of(Material.BARRIER, "&cRecipe required")
                        .lore(
                                "&7Add the items for a valid recipe",
                                "&7in the crafting grid to the left."
                        )
                        .build()
                );
            } else {
                return ClickableItem.of(result, (event) -> {
                    // Do something when clicking the result, for example add it to the player's inventory, or set it on their
                    // cursor
                });
            }
        });

        // Set close item in the bottom center
        contents.set(49, CloseItem.get());
    }
    
    private void matchRecipe(MenuContents contents) {
        ItemStack[][] matrix = new ItemStack[3][3];
    
        // Get all placed items from the crafting grid
        for (int craftingGridSlot : CRAFTING_GRID_SLOTS) {
            ItemStack itemStack = contents.getPlaceableItems().get(craftingGridSlot);
            if (itemStack == null || itemStack.getType().isAir()) continue;
    
            int row = (craftingGridSlot - 10) / 9;
            int column = (craftingGridSlot - 10) % 9;
    
            matrix[row][column] = itemStack;
        }
    
        Recipe recipe = /* ... match recipe logic */;
        if (recipe == null) {
            // No recipe found, clear
            contents.cache("RESULT", null);
            contents.refreshItem(25);
            return;
        }
    
        // Result found, set
        contents.cache("RESULT", recipe.getResult());
        contents.refreshItem(25);
    }
}
```
</details>

\
Now we know how to use the placeable items we can take a look at the next item on the list; [iterators](Iterators).