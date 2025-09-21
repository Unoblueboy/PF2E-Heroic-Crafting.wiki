# Opening the Heroic Crafting Menu

All of the functionality of this module is accessed via a menu called the Heroic Crafting Menu. To access it

1. Go to `compendium packs > Heroic Crafting > Heroic Crafting Macros`.
2. Drag the macro `Open Heroic Crafting Menu` onto your macro hotbar.
3. _(Optional)_ Select exactly one token on the current scene.
4. Execute the macro.

If you don't select a token in step 3, then the module will attempt to use the player character for your user. If your user doesn't have a player character set and you didn't select a token, then the menu won't open.

The Heroic Crafting Menu is only available for `character` type Actors, the type of actor used for player characters, otherwise the menu won't open.

Once the menu opens you should see something like this:

<img 
    src="images/heroic-crafting-menu/heroic-crafting-menu.png" alt-text="Image of the Heroic Crafting Menu"
    style="max-height:400px; max-width:400px">

# The Heroic Crafting Menu

As mentioned before, this is where all of the functionality of this module can be accessed from, there are a few parts to this menu which will describe briefly here and will describe in more detail on their respective pages.

## Character Summary

<img 
    src="images/heroic-crafting-menu/character-summary/character-summary.png" alt-text="Image of the Heroic Crafting Menu Character Summary"
    style="max-height:400px; max-width:400px">

At the top of the Heroic Crafting Menu you can see a summary of the character, this includes:

-   The character's name, level, & portrait
-   The character's current currency
-   The character's total crafting materials

You can click on the character portrait to open the character sheet:

The icon next to "Crafting Materials:" can be used to create a [Material Trove](Material-Trove.md) if it doesn't exist or edit the Generic Crafting Materials within if it does.

## Formulas Tab

On this tab, you can add formulas by dragging them onto the menu, and delete them using the trash icon (these actions sync with the formulas on the Actor Sheet).

<img 
    src="images/heroic-crafting-menu/formulas/add-delete-formulas.gif" alt-text="gif showing adding and deleting formulas"
    style="max-height:400px; max-width:400px">

## [Begin a Project](Begin-a-Project.md) Tab

On this tab, you are given some details about the formulas you have as well as buttons that allow you to Begin a Project. The columns are mostly self-explanatory however, the `Quantity` column denotes the maximum quantity of the item you can craft. You can also drag items onto this page to add formulas.

<img 
    src="images/heroic-crafting-menu/begin-project/begin-project.png" alt-text="Image of the Heroic Crafting Menu, Begin a Project tab"
    style="max-height:400px; max-width:400px">

## [Craft a Project](Craft-a-Project.md) Tab

Once you have Begun a Project, you will be able to see the details of ongoing projects on this tab as well as Craft a Project.

<img 
    src="images/heroic-crafting-menu/craft-project/craft-project.png" alt-text="Image of the Heroic Crafting Menu Craft a Project tab"
    style="max-height:400px; max-width:400px">

In addition to crafting a project, you can:

-   Create the item/ formula without rolling
-   Edit the details of the project, including DC and current value
-   Delete the project

You can also hover over the progress to view a progress bar

<img 
    src="images/heroic-crafting-menu/craft-project/craft-project-progress-hover.gif" alt-text="gif of progress bar showing when hovering over project progress"
    style="max-height:400px; max-width:400px">

## [Salvage an Item](Salvage-an-Item.md) Tab

On this tab you can salvage a variety of items. This tab has two sub-tabs

### Salvage New Tab

This tab allows you to begin salvaging items from your inventory, the only exceptions are:

-   Coins
-   Generic Salvage Materials
-   Generic Crafting Materials

<img 
    src="images/heroic-crafting-menu/salvage-item/salvage-new.png" alt-text="Image of the Heroic Crafting Menu, Salvage tab, Salvage New Tab"
    style="max-height:400px; max-width:400px">

### Salvage Existing Tab

This tab allows you to continue salvaging items in your inventory, here you can only salvage Generic Salvage Materials

<img 
    src="images/heroic-crafting-menu/salvage-item/salvage-existing.png" alt-text="Image of the Heroic Crafting Menu, Salvage tab, Salvage Existing Tab"
    style="max-height:400px; max-width:400px">

## [Reverse Engineering](Reverse-Engineering.md) Tab

On this tab, you can reverse engineer items from your inventory, breaking them down into salvage and Beginning a Project to craft their formula

<img 
    src="images/heroic-crafting-menu/reverse-engineer/reverse-engineer.png" alt-text="Image of the Heroic Crafting Menu, Reverse Engineering Tab"
    style="max-height:400px; max-width:400px">

## Other Tab

Currently, this tab only features a button to [Forage Crafting Resources](Forage-Crafting-Resources.md), but more buttons for other features may be added in the future.

<img 
    src="images/heroic-crafting-menu/other/other.png" alt-text="Image of the Heroic Crafting Menu, Other Tab"
    style="max-height:400px; max-width:400px">
