# Example
```java
Inventories.modify(myInventory)
    .lock(0, 1, 2, 3, 4, 5, 6, 7, 8)
    .onClick(e -> e.getWhoClicked().teleport(spawn), 18, 26);
```