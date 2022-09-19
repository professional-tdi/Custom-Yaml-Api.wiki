# Using the Custom-Yaml-Api

This API was designed to make your user experience as easy as possible whilst still having control over everything.

First, you're going to need to add the plugin to your Maven/Gradle build manager.

## Adding the repo
### Maven
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.professional-tdi</groupId>
    <artifactId>Custom-Yaml-Api</artifactId>
    <version>-SNAPSHOT</version>
</dependency>
```

### Gradle
```gradle
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}

dependencies {
        implementation 'com.github.professional-tdi:Custom-Yaml-Api:Tag'
}
```

Great! Now that we have the Custom-Yaml-Api in our plugin, we can start using it!

## Using the API
Let's create a class called `Home`
```java
public class Homes extends YamlFile {
    
}
```
Now we need to add our constructor
```java
public class Homes extends YamlFile {
    public Homes(JavaPlugin instance) {
        super("Homes", instance);
    }
}
```
_Note how we pass our filename as the first argument in the constructor._

Now you're free to add what ever Util methods you feel need be!
Here is an example of what you could do
```java
public class Homes extends YamlFile {
    public Homes(JavaPlugin instance) {
        super("Homes", instance);
    }

    /**
     * Add a home to a player's list.
     * @param homeName Name of the home
     * @param p The player to add the home to
     */
    public void addHome(String homeName, Player p) {
        getConfig().set("homes." + p.getUniqueId(), homeName);
    }

    /**
     * Retrieve all the given player's homes.
     * @param p The targeted player
     * @return A @{@code List<String>} of all the homes a player has
     */
    public List<String> getHomes(Player p) {
        return getConfig().getStringList("homes." + p.getUniqueId());
    }
}
```

Finally, in order for YML file to actually get called and such, we need to access in it our Main Class.

```java
// Main.java
@Override
public void onEnabled() {
    new Homes(this);
}
```
That's it! You've successfully made a custom yaml file. 
Now of course you can save the Homes object to a variable to use its method e.g.
```java
// onEnable()
Homes homes = new Homes(this);
homes.addHome("Dirt Shack", Bukkit.getPlayer("Billy"));
```

Custom-Yaml-Api automatically saves your yml files when the server turns off. If you're interested in changing this, please read [this](https://github.com/professional-tdi/Custom-Yaml-Api/wiki/(Optional)-Disabling-automatic-saving)