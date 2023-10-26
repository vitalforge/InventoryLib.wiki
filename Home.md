Welcome to the InventoryLib wiki!

# Initialize
```java
@Override
public void onEnable() {
    InventoryLib.initialize(getServer());
    
    var inv = Inventories.modifyNew(null, 3, "Example inventory")
        .lockBottom()
        .onClick(e -> e.getWhoClicked().teleport(spawn), 14)
        .getInventory();
    
    player.openInventory(inv);
}
```


# Example
```java
Inventories.modify(myInventory)
    .onClick(e -> {
        var item = e.getItem();
        item.setAmount(item.getAmount() + 1)
    }, 0, 1, 2, 3)
    .lock(Material.BARRIER, 0, 1, 2, 3) // Default material is currect item
    .lockHotbar(true)
    .lockBottomInventory(true)
    .setChange(mySecondInventory, 18)
    .setCommand("/say I changed my inventory", true, 18)
```