# Resource Manager

## Introduction
Spigot offers a resource section where plugin developers can upload their plugins for Bukkit, BungeeCord, Spigot or something else Minecraft related.

The SpigotSite API offers a great way to get these resources, download them and even edit them.

## Usage

All actions involving spigot resources require the Resource manager.
```java
ResourceManager resourceManager SpigotSite.getAPI().getResourceManager();
```

### Resource Categories
Spigot has a few resource categories. Despite them not changing that often they are not embedded in the API since they can be changed in the future. Examples of these categories are:
* Premium
* Bukkit
* BungeeCord
* ...

