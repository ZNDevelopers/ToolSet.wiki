# Making a ToolSet Module

I'll be working in Intellij IDEA but you can use whatever IDE you want.

---
**NOTE: ASSUMPTIONS**
This assumes you know how to code Java and how to use Intellij IDEA.

---

First you'll need to create a new Maven project, e.g. `ToolSetExample`.

## The XML stuff

In the pom.xml file, below `<version>...</version>`, add the following text:

```xml
<version>...</version>
<repositories>
    <repository>
        <!-- Spigot repository so you can use their API -->
        <id>spigot-repo</id>
        <url>https://hub.spigotmc.org/nexus/content/repositories/snapshots</url>
    </repository>
    <repository>
        <!-- ToolSet repository so you can use its API -->
        <id>toolset-repo</id>
        <url>http://zndevs.zoweb.me/repository/repository</url>
    </repository>
</repositories>
```

The code above tells Maven to reference Spigot and ToolSet's APIs so that you can use them. We will now add these repositories as dependencies, so that Maven knows what part of them to use. This goes directly after the repositories.

```xml
<repositories>...</repositories>
<dependencies>
    <dependency>
        <!--Spigot API-->
        <groupId>org.spigotmc</groupId>
        <artifactId>spigot-api</artifactId>
        <version>1.11.2-R0.1-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <!--Bukkit API-->
        <groupId>org.bukkit</groupId>
        <artifactId>bukkit</artifactId>
        <version>1.11.2-R0.1-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <!--ToolSet API-->
        <groupId>com.zndevs.toolset</groupId>
        <artifactId>ToolSet</artifactId>
        <version>alpha-0.2.0</version>
    </dependency>
</dependencies>
```
You'll notice we've added the Bukkit API here too, without specifying a repository. That's because it is included in Spigot.

## Plugin Config

Go to the `resources` directory and create the file `plugin.yml`.

Add a line:
```yaml
name: "ModuleNameGoesHere"
main: # nothing here yet
version: 1.0-SNAPSHOT
depend: [ToolSet]
```
Where `ModuleNameGoesHere` is your module's name.

This will tell ToolSet how to load your plugin. **Note**: If `depend` does not contain `ToolSet`, the site won't let you upload it.

![Plugin.yml file][plugin.yml]

Now we'll actually get in to coding!

## The Fun (Java) Stuff

Create a new package in the `src/main/java` folder and call it what ever the `groupId` you set was. Inside it, create a class called what ever your module's name is:

![Create New Class window][create new class]

By default this class doesn't extend anything. You will need to change this though, so that it extends `JavaPlugin`:
```java
// ...
public class ToolSetExample extends JavaPlugin {
    // ...                  ^^^^^^^^^^^^^^^^^^
}
```

Now create a method called `onEnable()`. This is standard for any Spigot plugin. Give it an `Override` decorator.
```java
// ...
@Override
public void onEnable() {
    // Nothing here yet.
}
// ...
```
Before we go any further, we need to make some edits to our `plugin.yml` file. Change the line:

```yaml
main: # nothing here yet

# to

main: "my.package.name.MyClassName"
```
where `my.package.name.MyClassName` is the class that we just made's path. For example, it might be `me.zoweb.toolsetexample.ToolSetExample`.

Back in your Java file, we need to start setting up ToolSet.

ToolSet's main thing is commands. Each command in ToolSet has it's own configuration and stuff like that.

To make a command, create another class:

```java
public class ExampleCommand implements ToolSetCommand {
    // This tells ToolSet what to do about options.
    @Override
    public ToolSetConfiguration setConfigurationDefaults(ToolSetConfiguration section) {
        // In here we set the default config options. This can get very long, we're working to improve that.
        try {
            // Set the name for the file that will be created. Call it something short but descriptive.
            section.setFileName("example-command.yml");
        } catch (IOException | InvalidConfigurationException err) {
            e.printStackTrace();
        }

        // Create the default config
        // Any message options (btw, every message should be editable) should have multiple options, described in the lines below:
        ConfigReload.setIfNotSet(section, "messages.player.[message-name].message", Options.prefix + "default message");
        ConfigReload.setIfNotSet(section, "messages.player.[message-name].enabled", true);
        ConfigReload.setIfNotSet(section, "messages.broadcast.[message-name].message", Options.prefix + "default message");
        ConfigReload.setIfNotSet(section, "messages.broadcast.[message-name].enabled", true);
        ConfigReload.setIfNotSet(section, "messages.console.[message-name].message", Options.prefix + "default message");
        ConfigReload.setIfNotSet(section, "messages.console.[message-name].enabled", true);
        // There are variables that can be used here too, which you can set in your code. That is too complex for this though.
        
        return section;
    }
    
    @Override
    public boolean onCommand(CommandSender sender, Command command, String s, String[] args) {
        // This runs whenever the command runs.
        // First we want to load the configuration set above.
        YamlConfiguration pluginConfig = Options.getDataOptions("home-command.yml");
        // And we'll create a new `CommandResponse` object. More info in that section of the wiki.
        CommandResponse response = new CommandResponse();
        
        // We won't do anything in this command yet. To end off, we'll run `response.sendMessages(sender)` and exit out by returning true.
        response.sendMessages(sender);
        return true;
    }
}
```

Now we need to tell ToolSet to register us as a command. We'll go back into `plugin.yml` and add:

```yaml
commands:
  example:
    description: Does some awesome stuff
```
Where `example` is what a player types in chat to run the command, i.e. `/example ...`.


// Finally to set the command up, we'll add the following to the main class:
```java
// ...
public void onEnable() {
    ConfigReload.registerIfEnabled(this, "example", new ExampleCommand());
}
// ...
```
Again, where `example` is what the player types (`/example`);

## Finally the easy stuff

Once your plugins are public, you should always upload them to the official site. They'll work without doing that, but won't get updates etc.

To upload your command, go to http://zndevs.zoweb.me/toolset/upload.html. There is a form here to fill out. Follow the steps (also described in this Wiki), agree to the T&Cs, and click "save". If you make an update, just do exactly the same thing, making sure to use the same password.

## That's all!

This is the only tutorial we currently have, and we haven't been able to make documentation yet. That *will* come, but it will take time too. If you want to get into making more complex 


[create new class]: data:image/png;base64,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
[plugin.yml]: data:image/png;base64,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
