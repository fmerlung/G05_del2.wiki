```
public static void setTitleText(int fieldNumber, String title)`
Sets the title of a field on the board.
fieldNumber : int [1:40]
title : String (Mind the length!)
```
```
public static void setSubText(int fieldNumber, String subText)
Sets the subText of a field on the board.
fieldNumber : int [1:40]
subText : String (Mind the length!)
```
```
public static void setDescriptionText(int fieldNumber, String description)
Sets the Description (The text shown in the center when mouse hovers) of a field on the board.
fieldNumber : int [1:40]
description : String (Mind the length!)
```
```
public static void addPlayer(String name, int balance, int r, int g, int b)
Adds a player to the board.
Max. 6 players.
name : String (Mind the length!) (Unique identifier of the player - no duplicates)
balance : int
r The RED part of the player color
g The GREEN part of the player color
b The BLUE part of the player color
```
```
public static void addPlayer(String name, int balance, Color color)
Adds a player to the board.
Max. 6 players.
name : String (Mind the length!) (Unique identifier of the player - no duplicates)
balance : int
color : Color
```
```
public static void setBalance(String name, int newBalance)
Sets the balance of a player if the player has been added.
name The name of the player
newBalance : int
```
```
public static void setCar(int fieldNumber, String name)
Places a car on the field.
All cars can be placed on the same field.
A car can only be placed if the corresponding player has been added.
If a car is placed on the same field multiple times, nothing more happens.
A car can not be placed on multiple fields simultaneously.
fieldNumber : int [1:40]
name The name of the player
```
```
public static void removeCar(int fieldNumber, String name)
Removes a car from the board.
If the car is not on the board, nothing happens.
fieldNumber : int [1:40]
name The name of the player
```
```
public static void removeAllCars(String name)
Removes all cars belonging to this player.
name The name of the player.
```