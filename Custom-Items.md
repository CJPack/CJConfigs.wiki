# Basic Items
A basic file will look like so
```
// Create the item
item -> {
    "unlocalizedName": "custom_item",
    "registryName": "custom_item"
}
// Register the item
items.register(item);

// Register the item renders
renders.register(item);

// Register a shaped recipe for the item
recipes.addShaped(item * 2, [
    [items.coal, items.coal, items.coal], 
    [items.coal, blocks.diamond_block, items.coal], 
    [items.coal, items.coal, items.coal]
]);
```
