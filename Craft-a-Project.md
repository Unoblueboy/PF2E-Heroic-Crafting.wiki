# Crafting a Project

Once you have [Begun a Project](./Begin-a-Project.md), you are now able to Craft a Project by going to the [Craft a Project Tab](./Heroic-Crafting-Menu.md#craft-a-project-tab) and clicking "Craft".

# Craft a Project Dialog

When you Craft a Project, a dialog will appear to get the details of what you're crafting, and how much you want to put into this crafting attempt

![Begin a Project Dialog](images/craft-a-project/dialog.png)

The dialog can broadly be split into 3 parts

## Item Summary

The very top of the dialog shows what the character is currently attempting to craft, including the item's name, level, image, as well as the quantity that is being crafted (this is only displayed if more than one is being crafted).

## Project Progression

Under the item summary, is a summary of the current progress of the project both graphically and numerically. When values are entered in the [material breakdown](#material-breakdown), the project progress bar will update to show the change in progression for different outcomes, different colours referring to different outcomes:

| Outcome          | Colour                                                             |
| ---------------- | ------------------------------------------------------------------ |
| Critical Success | ![#008000](https://placehold.co/15x15/008000/008000.png) `#008000` |
| Success          | ![#0000ff](https://placehold.co/15x15/0000ff/0000ff.png) `#0000ff` |
| Failure          | ![#ff4500](https://placehold.co/15x15/ff4500/ff4500.png) `#ff4500` |
| Critical Failure | ![#ff0000](https://placehold.co/15x15/ff0000/ff0000.png) `#ff0000` |

![Progress updating in the Craft a Project Dialog](images/craft-a-project/updating-progress.gif)

## Material Breakdown

The majority of the dialog is taken up by the Material Breakdown, where you can enter the duration you will be crafting for, as well as how much you will be putting towards crafting.

### Craft Duration

You can set the craft duration to one of three options:

-   Hour
-   Day
-   Week

Updating the craft duration will update the maximum cost you can contribute. When you set the craft duration to Hour, you will not be able to use currency to contribute towards the project.

![Craft a Project Dialog changing when updating craft duration](images/craft-a-project/updating-craft-duration.gif)

### Contributing Materials

When crafting a project, you can spend a max which is determined by the craft duration and the batch size (this can be modified further by feats). The materials that can be contributed to crafting a project can be separated into three categories

-   Currency
-   [Generic Crafting Materials](./Material-Trove.md#generic-crafting-material)
-   Other Materials
    -   This is represented by items in the Material Trove that are not Generic Crafting Materials

![Craft a Project Dialog changing when updating craft duration](images/craft-a-project/contributing-other-materials.png)

#### Contributing Other Materials

When you have other materials that you can contribute towards crafting, like with Currency and Generic Crafting Materials, you can enter a monetary value to contribute towards Crafting a Project. However, a few additional options also appear:

-   Quantity
    -   By default this is set to 0. If you have 1 or more of an item you can decide how many you want to use in this crafting attempt. The total contribution will be equal to the monetary value entered × the quantity entered. The quantity you choose will also be the number of items affected by the post use operation.
-   Post Use Operation
    -   Once the item is used in this crafting attempt, this will determine what happens to the item, there are 3 options to choose from:
        -   Decrease Item Value
            -   The total price of the item will decrease by the monetary value entered
        -   Delete Item
            -   The item will be deleted
        -   Do Nothing
            -   Nothing will happen to the item

You must contribute at least 1 cp total towards the project, once you have, you'll be able to press the "Craft Project" button.

# After Crafting a Project

Once you hit the "Craft Project" button a Check Roll Dialog will appear for the crafting check. Depending on how much was contributed, one of two things may occur.

## Roll a Check

If your contribution + the current value of the project is strictly less than the total max of the project (which is equal to the price of the item × the batch size), then a roll check dialog will appear for the crafting check. When you roll the check, a message will appear in the chat containing details of the attempt made, including the outcome.

![Roll a crafting check to Craft a Project](images/craft-a-project/roll-a-check.gif)

In the message will be a button to press to progress the project. If the progress causes the project's current value to equal to exceed its max, then the project will be completed and the item will be created, otherwise, the project will remain in the Craft a Project tab.

## Pay to Complete

If your contribution + the current value of the project is greater than or equal to the total max of the project (which is equal to the price of the item × the batch size), then a message will appear in chat with a button to get the auto-completed item. Clicking the button will create the item, add it to the character's inventory, and complete the project.

![Pay to Complete a Project](images/craft-a-project/pay-to-complete.gif)
