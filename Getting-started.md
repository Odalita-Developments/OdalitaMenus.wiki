In order to get started you would need to add the libary to your project using **maven** or **gradle**

Maven dependency:
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.odalita-developments.odalitamenus</groupId>
    <artifactId>core</artifactId>
    <version>version</version>
</dependency>
```


Gradle dependency:
```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}

dependencies {
    implementation 'com.github.odalita-developments.odalitamenus:core:version'
}
```
# Initilializing Menu Util

We choose for the static value in the code below because it allowes us to acces the menu class in other classes. You can choose to do this by using dependency injection or any other method as you see fit.
```java
    private static OdalitaMenus odalitaMenus;

    public void onEnable() {
        odalitaMenus = OdalitaMenus.createInstance(this);
    }
```

# Creating menu

In order to define the name and rows your would like your menu to have you'll need to add our annotation above your class as follow

```java
@Menu(
        title = "Test Pagination Menu",
        rows = 6
)
public class TestMenu {
}
```
Once you have completed the step above you will need to inhert the MenuProvider to complete the creation of your menu.
```java
@Menu(
        title = "Test Pagination Menu",
        rows = 6
)
public class TestPaginationMenu implements PlayerMenuProvider {

    @Override
    public void onLoad(@NotNull Player player, @NotNull InventoryContents inventoryContents ) {

    }
}
```

