# Getting Started
To start off, you need to make a file for your custom event. The default folder for where custom event files are stored is ``%APPDATA%\EXILED\Configs\EasyEvents\``, but if you've modified it in the plugin config, go there instead. Inside the folder, you need to create a new text file for your custom event. Keep note of the file name, because it will be used to run the event in the future.

## Writing Events
Once you have an event file created, you need to start writing the event. Events are made up of different commands that you can use to do certain actions. For example, you can modify custom spawns, teleport players around, lock the round, etc. You can view every command under the ``Commands`` section in the sidebar, along with examples on how to use it.

## Examples
Here is an example of an event called "Peanut Run". The event spawns everyone in as SCP-173, then starts the warhead. Everyone who escapes to the surface before the warhead detonates wins.

This event uses the [RoundLock command](https://github.com/PintTheDragon/EasyEvents/wiki/RoundLock), the [Spawn command](https://github.com/PintTheDragon/EasyEvents/wiki/Spawn) to spawn everyone in as SCP-173, and the [Detonate command](https://github.com/PintTheDragon/EasyEvents/wiki/Detonate) to start the warhead.

```
//Lock the round so it doesn't end immediately
roundlock

//Use the spawn command to spawn 100% of people in as SCP-173 (class ID 0)
spawn 0,100

//Start the warhead
detonate
```