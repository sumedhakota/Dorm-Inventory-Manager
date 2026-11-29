# Dorm-Inventory-Manager
This is a Java program that helps students plan and organize all their items that they need for their dorm. 

## The Problem
Living in a dorm means keeping track of belongings in a limited amount of space, so it can be difficult to remember
where different items are stored. This program will help organize that.


## MVP Scope
- Add items with a name, category, location, and quantity
- Remove items from the inventory
- View all items
- Search for specific items
- Save and load inventory information


## How It Works
When the program starts, it loads previously saved
inventory information from a text file. The user is then prompted to choose an option from the menu that consists of choices that add, view, remove, or search for items. Each item includes a name, category, location, and quantity. The menu continues to appear until the user presses the option to exit. When exiting, the program saves all the inventory information to a text file so that it can be accessed the next time the program is run.

## System Diagram
![Diagram of the Dorm Inventory Manager](SystemDiagram.png)


## Tech Stack
- Language: Java
- Libraries: ArrayList, Scanner, BufferedReader, PrintWriter
- Tools: VS Code, Terminal, GitHub
- Data Storage: Text file

## Installation and Running Instructions
First, make sure Java is installed on your computer. Use these instructions: https://www.oracle.com/java/technologies/downloads/
1. Clone the repository from GitHub
```bash
git clone https://github.com/sumedhakota/Dorm-Inventory-Manager.git
```
2. Open the project folder (Dorm-Inventory-Manager) and go to the src folder.
```bash
cd Dorm-Inventory-Manager/src
```
3. Compile the Java files using the command:
```bash
javac Item.java Inventory.java Main.java
```
4. Run the program using the command:
```bash
java Main
```

## Example Run
**Input:**

1

Name: Robe

Category: Bathroom

Location: Closet

Quantity: 1

**Output:**
Name: Robe - Category: Bathroom - Location: Closet - Quantity: 1



## Future Plans
- [x] add items with name, category, location, and quantity
- [x] remove items from inventory
- [x] view all items
- [x] search for specific items
- [x] save and load inventory
- [x] track quantity of each item
- [ ] create shopping list
- [ ] track item prices
- [ ] sort items by category

## Video Walkthrough
[Dorm Inventory Manager Video Walkthrough](https://youtu.be/LkIGCMFCp5I)
 

