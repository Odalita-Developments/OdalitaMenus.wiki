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

Once you have done this you can start by initializing the menu util in your plugin enable:
```java
    
    private static TriteMenus triteMenus;

    public void onEnable() {
        triteMenus = new TriteMenus(this);
    }


```

