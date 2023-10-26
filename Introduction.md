# List of methods
## class InventoryLib
```java
static initialize(Plugin plugin) // Initialising InventoryLib from your plugin
```

## class Inventories
```java
static InventoryModifier modify(Inventory inventory) // Start changing inventory
```

## class InventoryModifier
```java
onClick(ClickAction action, int... slots) // Set action on the click for slots

lock(int... slots)                        // Locking slots with their contents intact
lock(Material material, int... slots)     // Locking slots with replace their contents by new material item
lock(ItemStack item, int... slots)        // Locking slots with replace their contents by an item

lockHotbar(boolean lock)                  // Locking player's hotbar
lockInventory(boolean lock)               // Locking player's inventory
```