# How to disable automatic saving and using it's methods

If you're weird, you can feel free to disable automatic saving of custom yml files on disable by doing this in your onEnable
```java
// Main.java onEnable()
CustomYaml.save = false;
```

Now in order to save your files you can use the helper function in `YamlFile`
```java
// Class that extends YamlFile
saveFile();
```

Enjoy!