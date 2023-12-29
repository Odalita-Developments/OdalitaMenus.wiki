## Scrollable

Scrollable is used to scroll through pages instead of switching to a whole new page like the pagination. Scrollable is
very easy to use and to setup. Let's take a look at the how we can initialize a scrollable.

***

The initialization of a scrollable is through [MenuContents](MenuContents), where you can use the
method `MenuContents#scrollable`, this method will create a builder interface with the following:
\
\
**Single scrollable**

```java
Scrollable scrollable = MenuContents#scrollable(String id, int showYAxis, int showXAxis) // Give this scrollable an id, the amount of rows it will show on the y axis and the amount of columns on the x axis
        .items(List<MenuItem> items) // A list of default items (Optional)
        .single(int startRow, int startColumn) // Mark this scrollable will be a single type scrollable, starting at the slot positions given.
        .horizontally(); // Use either horizontally or vertically to define the direction of this scrollable
        .vertically();
```

\
**Pattern scrollable**

```java
Scrollable scrollable = MenuContents#scrollable(String id, int showYAxis, int showXAxis) // Give this scrollable an id, the amount of rows it will show on the y axis and the amount of columns on the x axis
        .items(List<MenuItem> items) // A list of default items (Optional)
        .pattern(int startRow, int startColumn, Class<? extends ScrollableDirectionPattern> patternClass) // Mark this scrollable will be a single type scrollable, starting at the slot positions given.
        .horizontally(); // Use either horizontally or vertically to define the direction of this scrollable
        .vertically();
        .repeated(); // Optionally you can use this to repeat the pattern to prevent creating a pattern that is thousands of numbers long
```

Now that we know how we can initialize the scrollable, let's take a look at the different types in the next headers.

# Single

Single is the easiest, it's just a bunch of items in a list, and it scrolls either horizontally or vertically.

# Pattern

Pattern is getting a little more complex, here we have to create a pattern first. Let's take a look at how we can do
that.
\
Let's say we want to create a snake kind of scrollable like this:
\
![scrollable_snake_pattern.png](images/scrollable_snake_pattern.png)
\
We need to create a pattern for this to simplify it for ourselves:

```java
public final class ExamplePattern implements ScrollableDirectionPattern {

    @Override
    public @NotNull List<@NotNull String> getPattern() {
        return List.of(
                "01|##|09|10|11|##|19|20|21",
                "02|##|08|##|12|##|18|##|22",
                "03|##|07|##|13|##|17|##|23",
                "04|05|06|##|14|15|16|##|24"
        );
    }
}
```

Now that we have created our pattern, we need to register it like this:

```java
public final class TestPlugin extends JavaPlugin {
    
    private OdalitaMenus odalitaMenus;

    @Override
    public void onEnable() {
        odalitaMenus = OdalitaMenus.createInstance(this);
        
        // Register the pattern
        odalitaMenus.registerPattern(new ExamplePattern());
    }
}
```

Now that we have registered the pattern we can use it in the scrollable builder like this:

```java
.pattern(int startRow, int startColumn, ExamplePattern.class)
```

\
Now this will work but then we only have 9 columns we can use, we want to extend it to be as many as we want, but we
don't want to continue with making this pattern bigger and bigger. So that is where the repeated pattern comes into
place. Let's take a look at it in the next header

# Repeated pattern

The repeated pattern will repeat the pattern your created in the direction you provided. So if we want to make our
snake pattern infinite, we just have to use the first 4 columns, because those are unique and the rest can be repeated.
\
So let's take a look at how our pattern would look like if we use the repeated pattern strategy:

```java
public final class ExamplePattern implements ScrollableDirectionPattern {

    @Override
    public @NotNull List<@NotNull String> getPattern() {
        return List.of(
                "01|##|09|10",
                "02|##|08|##",
                "03|##|07|##",
                "04|05|06|##"
        );
    }
}
```

A little smaller huh? There is just one thing we need to do in the builder and that is the following:

```java
.repeated();
```

If we end the builder with this method, we tell the scrollable to repeat the pattern if necessary. So now we can add as
many items as we want and it will just continue to make the snake pattern for us.
\
_(Keep in mind that repeated can't be used when you have selected both directions using `horizontallyAndVertically()` in
the builder)_
\
\
Now we know how to use the scrollable we can take a look at the next item on the list; [menu frames](Frames).