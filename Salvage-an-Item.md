# Salvaging an Item

To Salvage an Item, you have two options:

1. Pressing the "Salvage" button next to an item on the [Salvage an Item Tab](./Heroic-Crafting-Menu.md#salvage-an-item-tab) of the Heroic Crafting Menu
2. Pressing the "Salvage item" button at the top of the Begin a Project Tab of the Heroic Crafting Menu

Doing this will open the Salvage an Item Dialog

# Salvage an Item Dialog

When you Salvage an Item, a dialog will appear to get the details of the item you want to salvage, how much you can salvage from the item, and how long you want to salvage for.

![Basic Salvage an Item Dialog](images/salvage-an-item/basic-dialog.png)

The Salvage an Item Dialog is made up of 4 parts

## Item Summary

The item summary is the top-most part of the dialog and shows general details about the item including its name, level, and image of the item

If you open the dialog without having chosen an item to salvage before hand, this will be the only window that will be available until you drag in an item to salvage. This will only accept physical items from the character's inventory.

![Dragging items into a blank item summary](images/salvage-an-item/blank-item-summary.gif)

If the dialog opens with an item already present, then the item cannot be changed.

![Dragging items into a filled item summary](images/salvage-an-item/filled-item-summary.gif)

## Savvy Teardown

If the player has the feat "Savvy Teardown", then there will be an option to toggle this on and off.

![Toggling savvy teardown](images/salvage-an-item/toggle-savvy-teardown.gif)

## Salvage Max

In this part, you can view what the maximum amount you can salvage from an item is. If the item is [Generic Salvage Material](#generic-salvage-material) then this value cannot be edited, otherwise it can and has a default value equal to half the item's price and an upper bound of 75% of the item's price.

![Salvage Max Changing as item salvaged changes](images/salvage-an-item/salvage-max.gif)

## Results Summary

At the bottom of the dialog is a summary of the materials gained from salvaging, and the duration you want to salvage for. By default the income only shows results for success and failure, if the results for Critical Failure and Critical Success would be different, then they will also be shown.

# After Salvaging an Item

When you hit the "Salvage" button at the bottom of the dialog, the following will happen:

## Rolling the Check

A roll check dialog will appear to salvage the item. Once you roll the check, a message will appear in chat with details of what you salvaged, how much you were able to salvage per hour, and options for how long you want to salvage for. There will at most be three options

1. Salvage for 1 hour
2. Salvage for the number of hours entered in the Salvage an Item Dialog
3. Salvage for the number of hours needed to completely salvage the item

If any of these options overlap, or represent times strictly longer than the maximum time needed to salvage the item, then they will not appear in the chat message.

![Rolling Check to Salvage an Item](images/salvage-an-item/roll-check.gif)

## Getting your Salvage

Once you click one of the buttons you will be given Generic Crafting Materials (or currency if you don't have a [Material Trove](./Material-Trove.md)) depending on the amount of time you choose to salvage for, and the buttons in the chat message will be disabled. Then a few other things will happen:

-   If you completely salvage the item, then the item will be deleted.
-   Else if you salvage Generic Salvage Material but don't completely salvage it, then the price will be updated to the value of remaining materials you can salvage from it.
-   Otherwise, if you salvage an item that isn't Generic Salvage Material and don't completely salvage it, then the original item will be deleted and a new Generic Salvage Material will be created to represent the remaining materials you can salvage from the original item.

![Full Process of Salvaging an Item](images/salvage-an-item/full-process.gif)

# Generic Salvage Material

This is an item used by the system to represent items that have been partially salvaged already.
