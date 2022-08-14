In order to get started you would need to add the libary to your project using **maven** or **gradle**

***

Maven Dependency:
```xml
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>

	<dependency>
	    <groupId>com.github.TryDev07</groupId>
	    <artifactId>TriteMenus</artifactId>
	    <version>-SNAPSHOT</version>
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
	        implementation 'com.github.TryDev07:TriteMenus:-SNAPSHOT'
	}
```
***
# Initilializing Menu Util

We choose for the static value in the code below because it allowes us to acces the menu class in other classes. You can choose to do this by using dependency injection or any other method as you see fit.
```java
    private static TriteMenus triteMenus;

    public void onEnable() {
        triteMenus = new TriteMenus(this);
    }
```

