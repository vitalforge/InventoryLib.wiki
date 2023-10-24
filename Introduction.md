```java
new ModifiableInventory(firstInventory)
    .setLockItem(Material.BARRIER) // default AIR
    .lockSlot(0, 1, 2, 3)
    .onClick(e -> player.openInventory(secondInventory), 18, 26)
    .modify()
```