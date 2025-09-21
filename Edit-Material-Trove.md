# Opening the Edit Material Trove Dialog

Click the <img src="images/font-awesome-svg/pen-to-square-solid-full.svg" alt-text="Pen to Square" width="20px" height="20px"> icon next to the "Crafting Materials:" text and the Edit Material Trove Dindow should appear.

![Opening the Edit Material Trove Dialog](images/edit-material-trove/open-dialog.gif)

# Edit Material Trove Dialog

The Edit Material Trove Window is a simple UI allowing you to edit the value of the Material Trove for a selected character. The window has 2 tabs:

## Edit

When you use this tab, the Material Trove will have its value set to the value you enter. You can set it to any value you wish as long as it is positive (it will not allow you to enter negative values)

![Set Material Value](images/edit-material-trove/edit/no-use-coins.gif)

If you toggle "Use Coins" at the bottom, then the difference in value will be transferred to/from the character's currency. When "Use Coins" is toggled you will not be able to add more to the Material Trove than your character currently has in coins (e.g. if your character has 4gp then only 4gp can be added to the Material Trove), and you will not be able to add more coins to your currency than you have in your Material Trove.

![Set Material Value with Use Coins Toggled](images/edit-material-trove/edit/use-coins.gif)

## Add/Subtract

When using this tab, you can add or subtract the value you enter to the Material Trove's current value. You can increase the value as much as you like, but the Material Troves value can never go below 0gp. You can toggle between adding and subtracting the entered value by clicking the "+" or "-" button next to the number inputs.

![Add/Subtract Material Value](images/edit-material-trove/add-sub/no-use-coins.gif)

If you toggle "Use Coins" at the bottom, then the difference in value will be transferred to/from the character's currency. When the button shows "+" then the value entered will be transferred from the character's currency to the Material Trove and is bounded by the amount of currency the player has. When the button shows "-" then the value entered will be transferred from the Material Trove to the character's currency and is bounded by the current value of the Material Trove.

![Add/Subtract Material Value with Use Coins Toggled](images/edit-material-trove/add-sub/use-coins.gif)
