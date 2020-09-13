# Teleport
Teleport is a command that allows you to teleport players to a specific location by their role. It uses the same names found in the RemoteAdmin teleport menu. Here's how it looks:
```
teleport classId,LOCATION [classId,LOCATION...]
```
You can specify as many arguments as you want in the teleport command. The first part of an argument (``classId``) is the ID of the class you want to teleport. The second part (``LOCATION``) is the name of the location you want to teleport them to.

## Examples
If you want to teleport every Scientist to 914 you can use this:
```
teleport 6,914
```

***

If you want to teleport every Scientist to 914, and every Class-D into 372's room, you can use:
```
teleport 6,914 1,372
```

## Limitations
Class IDs range from 0 to 17, so your ``classId`` should be in that range.

The teleport command can only be run once, so make sure you put all of your teleports into one comamnd.