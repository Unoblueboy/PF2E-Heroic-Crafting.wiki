# The Material Trove

The Material Trove is an item used by the module to determine what the actor can use for crafting. Generally, the Material Trove will contain [Generic Crafting Materials](#generic-crafting-material), which can be used in place of currency when [Beginning a Project](Begin-a-Project.md) and [Crafting a Project](./Craft-a-Project.md).

Other items can be added to the Material Trove, and will then become available to use when Crafting a Project, but not when Beginning a Project.

Material Troves can only be created for `character` type Actors, the type of actor used for player characters, otherwise the item will not be created. Each character can only have a maximum of _one_ Material Trove.

Throughout the wiki, there will be mentions of the value of a Material Trove, this refers to the total value the Generic Crafting Materials that can currently be found in the Material Trove of a give actor.

## Creating a Material Trove

There are 2 ways to create a material trove

1. Drag a Material Trove from the Heroic Crafting Items Compendium onto a character
   ![Create Material Trove from Compendium](images/material-trove/create/create-material-trove-from-compendium.gif "a title")

2. Click the `+` icon next to "Crafting Materials:" in the Heroic Crafting Menu
   ![Create Material Trove from Heroic Crafting Menu](images/material-trove/create/create-material-trove-from-menu.gif "a title")

You will be able to tell that you have successfully created a Material Trove as the text next to "Crafting Materials:" in the Heroic Crafting Menu should no longer be empty, and you should have a Material Trove in your inventory.

## Editing a Material Trove

Once you have a Material Trove there are a few ways you can edit it.

### Dragging Items into/out of the Material Trove

The Material Trove is a container so you can drag most items into/out of the Material Trove without any hesitation. Items within the Material Trove will be available to use when Crafting a Project, but not when Beginning a Project.

The only exception to the above is dragging [Generic Crafting Materials](#generic-crafting-material) into/out of the Material Trove

### Dragging Generic Crafting Material into/out of the Material Trove

Dragging Generic Crafting Materials out of the Material Trove acts the same as other items, however these materials will no longer be available to the character when crafting.

Dragging Generic Crafting Materials into the Material Trove will not result in the item being added to the Material Trove like other items, instead, its total price will be added to the value of the Material Trove and the Dragged Generic Crafting Materials will be deleted from the inventory.

### Editing via the Heroic Crafting Menu

The easiest way to edit the value of a Material Trove is to open the [Edit Material Trove Dialog](Edit-Material-Trove.md) via the Heroic Crafting Menu.

# Generic Crafting Material

Generic Crafting Material is an item used by the module to represent general-purpose crafting materials that are stored in a Material Trove. A Material Trove should at any given time have 2 different Generic Crafting Material items with different bulks:

-   Light Bulk
    -   This may have a quantity greater than one, its price should be equal to the weekly spending limit of the carrying character divided by 20.
-   Negligible Bulk
    -   This should have a quantity equal to one and have a price strictly less than a Generic Crafting Material of light bulk

Dragging a Generic Crafting Material from outside a character with a material trove's inventory onto said character, will result in the value of Generic Crafting Material being added to the Material Trove's value.

The module should handle the cases of creating and modifying the Generic Crafting Material however, it does use a lot of hooks to do this so a weird edge case may come up that has not been accounted for. If you find any bugs, let me know by opening an issue and let me know where it fails.
