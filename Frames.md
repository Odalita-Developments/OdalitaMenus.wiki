With menu frames you can create small menu pieces which can be used across multiple menus.
\
It's kind of like an HTML iframe where you can for example put a YouTube video in it.
\
This works the same, but then for menus.
\
\
Let's start with how we create a menu frame. This is done the same way as a normal menu, but instead of using a
inherited interface of `MenuProvider` we use a inherited interface of `MenuFrameProvider`. Again, we have 2 default
frame providers you can use; `GlobalMenuFrameProvider` and `PlayerMenuFrameProvider`.
\
Also instead of using the `Menu` annotation, we now use the `MenuFrame` annotation.
\
So let's create a menu frame:

```java

@MenuFrame(
        width = 7,
        height = 5
)
public final class TestFrame implements PlayerMenuFrameProvider {

    @Override
    public void onLoad(@NotNull Player player, @NotNull InventoryContents inventoryContents) {
    }
}
```

As you can see, it's not really different from a normal menu.
\
\
Now there comes a part you have to get used to, the slots, slots are calculated with the width and height specified in
the `MenuFrame` annotation. So if we have a width of 7 and a height of 5, we have 34 slots. It works exactly the same as
a normal chest with 3 rows where the width would be 9 and the height 3.
\
\
So to give a little demonstration how to use this:
\
![frame_slots.png](images/inventory_34_with_slots_menu_frame.png)
\
So it's basically the same as a normal inventory, but instead of counting from 0 to 53 with 9 columns and 6 rows, we
count from 0 to 34 with 7 columns and 5 rows.
\
\
Now that we know how the slot counting works, let's set an item on slot 17 in the frame, to put it in the center:

```java

@MenuFrame(
        width = 7,
        height = 5
)
public final class TestFrame implements PlayerMenuFrameProvider {

    @Override
    public void onLoad(@NotNull Player player, @NotNull InventoryContents inventoryContents) {
        inventoryContents.setDisplay(17, Material.DIAMOND);
    }
}
```

\
Now that we have created our frame, we have to implement it in a menu. But first let's take a look at the 6 row chest
inventory to know where we want to put our frame:
\
![six_row_inventory.png](images/full_inventory_with_slots.png)
\
Let's say we want to put our frame at slot 11, which means it will cover the part from (top left) slot 11 to (bottom
right) slot 53.
\
So that means our frame will be put in the menu like this:
\
![six_row_inventory_outlined_frame.png](images/full_inventory_with_slots_outlined_frame.png)
\
\
Now let's create a menu to register and load our frame:

```java

@Menu(
        title = "Test frame menu",
        type = MenuType.CHEST_6_ROW
)
public final class TestFrameMenu implements PlayerMenuProvider {

    @Override
    public void onLoad(@NotNull Player player, @NotNull InventoryContents inventoryContents) {
        inventoryContents.registerFrame("test-frame", 11, TestFrame.class);
        inventoryContents.loadFrame("test-frame");
    }
}
```

\
Now we have registered and loaded our frame in the menu, so let's take a look at the result:
\
![frame_result.png](images/first_frame_result.png)
\
\
Now let's create a second frame with a paper instead of a diamond to switch between the two frames and see how that'll
look:

```java

@MenuFrame(
        width = 7,
        height = 5
)
public final class OtherTestFrame implements PlayerMenuFrameProvider {

    @Override
    public void onLoad(@NotNull Player player, @NotNull InventoryContents inventoryContents) {
        inventoryContents.setDisplay(17, Material.PAPER);
    }
}
```

\
\
Now let's register this frame too and add a button to switch between the two frames:

```java

@Menu(
        title = "Test frame menu",
        type = MenuType.CHEST_6_ROW
)
public final class TestFrameMenu implements PlayerMenuProvider {

    @Override
    public void onLoad(@NotNull Player player, @NotNull InventoryContents inventoryContents) {
        inventoryContents.registerFrame("test-frame", 11, TestFrame.class);
        inventoryContents.registerFrame("other-test-frame", 11, OtherTestFrame.class);

        // Default loaded frame
        inventoryContents.loadFrame("test-frame");

        inventoryContents.setClickable(0, Material.BOOK, "Switch frame", (event) -> {
            // Switch between the two frames, unload does not have to be called,
            // it will be called automatically if there is already a frame loaded

            String loadedFrameId = inventoryContents.loadedFrameId();
            if (loadedFrameId != null && loadedFrameId.equals("test-frame")) {
                inventoryContents.loadFrame("other-test-frame");
            } else {
                inventoryContents.loadFrame("test-frame");
            }
        });
    }
}
```

\
Now let's take a look at the result:
\
![frame_result.png](images/second_frame_result.png)
![frame_result.png](images/third_frame_result.png)
\
Great! We have successfully created a menu frame and used it in a menu.
\
\
Now there is one more option we can use with frames, and that is the overlay slots. Let's say we use the frames from
above again. And we want to add a close item to the menu at the bottom center, the problem is that slot is used by the
frame. The solution to this is to register that slot (49) as a frame overlay slot in the menu.
\
Let's do that:

```java

@Menu(
        title = "Test frame menu",
        type = MenuType.CHEST_6_ROW
)
public final class TestFrameMenu implements PlayerMenuProvider {

    @Override
    public void onLoad(@NotNull Player player, @NotNull InventoryContents inventoryContents) {
        inventoryContents.registerFrame("test-frame", 11, TestFrame.class);
        inventoryContents.registerFrame("other-test-frame", 11, OtherTestFrame.class);

        // Default loaded frame
        inventoryContents.loadFrame("test-frame");

        inventoryContents.setClickable(0, Material.BOOK, "Switch frame", (event) -> {
            // Switch between the two frames, unload does not have to be called,
            // it will be called automatically if there is already a frame loaded

            String loadedFrameId = inventoryContents.loadedFrameId();
            if (loadedFrameId != null && loadedFrameId.equals("test-frame")) {
                inventoryContents.loadFrame("other-test-frame");
            } else {
                inventoryContents.loadFrame("test-frame");
            }
        });

        // Set slot 49 as an overlay slot
        inventoryContents.registerFrameOverlaySlots(49); // You can register multiple slots at once

        // Set a close item at slot 49
        inventoryContents.set(49, CloseItem.get());
    }
}
```

\
Now let's take a look at the result:
\
![frame_result.png](images/second_frame_result_with_close_item.png)
![frame_result.png](images/third_frame_result_with_close_item.png)
\
Now we have 2 frames registered and a button to switch between them, and a close item at the bottom that can't be
overwritten by the frames.

# Providers

Menu frames also have providers and loaders, the only difference with [Menu providers](MenuProviders)
and [Menu provider loaders](MenuProviders#loader) are the interfaces.
\
Frames use the `MenuFrameProvider` interface for providers and `MenuFrameProviderLoader` for loaders.
\
\
Also registering custom provider loaders uses a different method; `OdalitaMenus#registerFrameProviderLoader()`.

# Unavailable InventoryContents methods

For now there are two features that can't be used inside a menu frame, those are `Placeable items` and `Menu frames`, so
you can't register/load/unload a frame inside a frame.