# Tutorial - User Authentication

## Introduction
User authentication has various advantages. It allows getting more data from the Spigot site since users have more rights then guests and it also allows getting personal information that not everyone can see.

But perhaps the biggest reason to authenticate a use could be to edit specific things on the Spigot site or add posts, messages ,...

## Usage

The user manager is what we will be using to authenticate a user. 
```java
UserManager userManager = SpigotSite.getAPI().getUserManager();
```

Next we will authenticate the user with a username and password.
```java
User user = userManager.authenticate("md_5","I<3Spigot");
```
The user manager will return the user on a successful authentication. Since this authentication
is done live you should always use this on a separated thread or task.
