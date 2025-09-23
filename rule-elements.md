# Rule Elements

Before you read this page, I advise you read the [Quickstart Guide For Rule Elements](https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements) page on the Foundry PF2E system wiki.

This module adds 2 custom rule elements to help with general automation, and to allow GMs to possibly create their own items to modify the ways a character can perform certain actions. These 2 rule elements are:

## Heroic Crafting - Modify Constant

The ModifyConstant Rule Element modifies a given constant used during one of the actions in a specified way. The choice of constants are as follows:

-   `spendingLimit`, this is the base spending limit used for the Craft a Project Action, represented by UnsignedCoins type data.
-   `batchSize`, this is a number indicating the maximum batch size that you can craft when to Begin a Project
-   `rushCost`, this is a boolean whether or not the Craft a Project action should include a rush cost

Every ModifyConstant Rule Element must specify what operation is done on the data, and the value to use for this operation (with 1 exception), how it works depends on the constant:

-   `add` adds the value specified to the current data.
-   `subtract` subtracts the value specified from the current data.

In these cases, the value must resolve to the same type as the type of the constant (i.e. an UnsignedCoins for `spendingLimit`, a number for `batchSize`)

-   `multiply` multiplies the current data by the value specified.
-   `divide` divides the current data by the value specified.

In these cases the value must resolve to a number.

-   `downgrade` sets the current data to the value specified if the value specified is less than the current data.
-   `upgrade` sets the current data to the value specified if the value specified is greater than the current data.
-   `override` sets the current data to the value specified.

In these cases, the value must resolve to the same type as the type of the constant (i.e. an UnsignedCoins for `spendingLimit`, a number for `batchSize`, a boolean for `rushCost`). In the case of `rushCost`, `false` is considered to be "less than" `true`.

-   `and` performs the AND boolean operation on the current data and the specified value.
-   `or` performs the OR boolean operation on the current data and the specified value.
-   `nand` performs the AND boolean operation on the current data and the specified value, then performs the NOT operation on the result.
-   `nor` performs the OR boolean operation on the current data and the specified value, then performs the NOT operation on the result.
-   `xor` performs the EXCLUSIVE OR boolean operation on the current data and the specified value.

These can only be used where the current data is a boolean (i.e. the constant is `rushCost`), and the specified value must resolve to a boolean.

-   `not` performs the NOT boolean operation on the current data.

This can only be used where the current data is a boolean (i.e. the constant is `rushCost`) and is the only case where a value does not need to be specified.

Each operation has a default priority, which can be easily edited in the rule element UI. Things with an earlier priority (i.e. a lower number) act first, so if you have a change that needs to happen last move the priority higher.

```
multiply: 10
divide: 10
add: 20
subtract: 20
downgrade: 30
upgrade: 40
override: 50
and: 50
or: 50
nand: 50
nor: 50
xor: 50
not: 50
```

Some simple examples: As part of the Quick Crafting feat, the character can double their spending limit when Crafting a Project. To do this we can use the rule element below

```JSON
{
    "key": "ModifyConstant",
    "constant": "spendingLimit",
    "operation": "multiply",
    "value": 2,
    "predicate": ["action:craft-project"]
}
```

Here the predicate is used to make sure that the spending limit is only doubled when crafting a project.

You can also use the feat to only work with certain kinds of items.

```JSON
{
    "key": "ModifyConstant",
    "constant": "batchSize",
    "operation": "add",
    "value": 2,
    "predicate": [
        "heroic:crafting:item:trait:consumable",
        "action:begin-project"
    ]
}
```

Here the maximum batch size is increased by 2 for consumable items when Beginning a Project. To learn more about the possible roll-options you can use, look at the [Roll Options](#roll-options) section at the bottom of the page.

## Heroic Crafting - Modify Progress

The ModifyProgress Rule Element modifies the monetary progress of an action, depending on the outcome. The outcomes that can be specified are as follows:

-   `criticalFailure`
-   `failure`
-   `success`
-   `criticalSuccess`

Every ModifyProgress Rule Element must specify what operation is done on the data, and the value to use for this operation:

-   `add` adds the value specified to the current data.
-   `subtract` subtracts the value specified from the current data.

In these cases, the value must resolve to the SignedCoins type

-   `multiply` multiplies the current data by the value specified.
-   `divide` divides the current data by the value specified.

In these cases the value must resolve to a number.

-   `downgrade` sets the current data to the value specified if the value specified is less than the current data.
-   `upgrade` sets the current data to the value specified if the value specified is greater than the current data.
-   `override` sets the current data to the value specified.

In these cases, the value must resolve to the SignedCoins type.

Each operation has a default priority, which can be easily edited in the rule element UI. Things with an earlier priority (i.e. a lower number) act first, so if you have a change that needs to happen last move the priority higher.

```
multiply: 10
divide: 10
add: 20
subtract: 20
downgrade: 30
upgrade: 40
override: 50
```

Some examples: As part of the Dismantler feat, the character can double the amount of salvage they gain when salvaging. To do this we can use the rule element below

```JSON
{
    "key": "ModifyProgress",
    "operation": "multiply",
    "value": 2,
    "outcome": [
        "criticalFailure",
        "failure",
        "success",
        "criticalSuccess"
    ],
    "predicate": [
        "action:salvage-item"
    ]
}
```

Here we specify all outcomes to make sure that the salvage gained is doubled regardless of outcome.

For the Midnight Crafting feat, we have a similar case, however the progress only doubles on a critical failure to Craft a Project using Midnight Crafting.

```JSON
{
    "key": "ModifyProgress",
    "operation": "multiply",
    "value": 2,
    "outcome": [
        "criticalFailure"
    ],
    "predicate": [
        "action:craft-project",
        "midnight-crafting"
    ]
}
```

The Hyperfocus feat adds progress on a critical success depending on the duration of crafting. Below is the case for a week, where we add the value of the spending limit for 1 day according to the character's level (e.g. for a level 5 character, this would add the daily spending limit for a level 5 character (8 gp)).

Here the value refers to an [object specified by heroic crafting](#heroic-crafting-additional-data) for easy access to certain constants within rule elements

```JSON
{
    "key": "ModifyProgress",
    "operation": "add",
    "value": "{heroiccrafting|actor.spendingLimit.day}",
    "outcome": [
        "criticalSuccess"
    ],
    "predicate": [
        "action:craft-project",
        "heroic:crafting:duration:week"
    ]
}
```

# Heroic Crafting Additional Data

Both the Heroic Crafting rule elements can make use of specific heroic crafting data within their rule elements. An example of this can be seen in the Hyperfocus rule element above. The full data that can be accessed looks something like:

```typescript
{
    spendingLimit: {
        1: {
            hour:   { sp: 3 },
            day:    { gp: 1, sp: 2 },
            week:   { gp: 6 },
        },
        ...,
        20: {
            hour:   { gp: 800 },
            day:    { gp: 3200 },
            week:   { gp: 16000 },
        },
    },
    gatheredIncome: {
        0:  { sp: 1 },
        ...,
        20: { gp: 300 },
    },
    actor: {
        spendingLimit: {
            hour:   { gp: 2 },
            day:    { gp: 8 },
            week:   { gp: 40 },
        },
        gatheredIncome: { gp: 2 },
    }
},

```

If you are more comfortable looking at types, it can be found [here](#heroic-crafting-injectable)

where `actor` field contains the spending limits and gathered income specific for the level of the actor the rule element is on (in this example a level 5 actor). The `gatheredIncome` field contains the gathered income for levels 0 to 20 and the `spendingLimit` field contains the hourly, daily, and weekly spending limits for levels 1 to 20.

Some examples:

-   To access the gathered income for level 4, you would use `{heroiccrafting|gatheredIncome.4}`
-   To access the hourly spending limit for level 16, you would use `{heroiccrafting|spendingLimit.16.hour}`
-   To access the weekly spending limit for the actor the rule element is on, you would use `{heroiccrafting|actor.spendingLimit.day}`

# types

## Signed Coins

This type represents some value of coins, whether positive or negative, and is defined below

```typescript
type SignedCoins = {
	cp?: number;
	sp?: number;
	gp?: number;
	pp?: number;
	isNegative?: boolean;
};
```

for example `{gp: 10}` will be interpreted to be an amount equal to 10 gp, while `{cp: 5, sp: 6, isNegative: true}` will be interpreted to be an amount equal to -(6 sp, 5cp). Any missing denominations are assumed to be 0, and if is `isNegative` is missing it is assumed `false` so an empty object (`{}`) will be interpreted to be 0 gp.

If you every need to create a SignedCoins object, take care that all of the denominations are non-negative integers.

## Unsigned Coins

This type represents some amount of coins and is defined below

```typescript
type UnsignedCoins = {
	cp?: number;
	sp?: number;
	gp?: number;
	pp?: number;
	isNegative: never;
};
```

for example `{gp: 10}` will be interpreted to be an amount equal to 10 gp, while `{cp: 5, sp: 6}` will be interpreted to be an amount equal to 6 sp, 5cp. Any missing denominations are assumed to be 0, so an empty object (`{}`) will be interpreted to be 0 gp.

the last line of the type shows that UnsignedCoins never have the `isNegative` property, indicating that there is no such thing as a negative UnsignedCoin.

## Heroic Crafting Injectable

Below is the type for the injectable added by heroic crafting.

```typescript
type injectable = {
	spendingLimit: Map<number, SpendingLimitRecord>;
	gatheredIncome: Map<number, UnsignedCoins>;
	actor?: {
		spendingLimit: SpendingLimitRecord;
		gatheredIncome: UnsignedCoins;
	};
};

type SpendingLimitRecord = {
	hour: UnsignedCoins;
	day: UnsignedCoins;
	week: UnsignedCoins;
};
```

# Roll Options

There are several roll options that have been added to make automation easier, these can be categorised as follows:

## Durations

These roll options denote a duration for a heroic crafting action, the durations that currently exist are as follows:

| Duration | RollOption                      |
| -------- | ------------------------------- |
| 1 Hour   | `heroic:crafting:duration:hour` |
| 1 Day    | `heroic:crafting:duration:day`  |
| 1 Week   | `heroic:crafting:duration:week` |

## Items

When working on an item (e.g Begin a Project, Craft a Project, Salvage an Item), roll options will be added for the item. These roll options will start with `heroic:crafting:item:...` where `...` will be replaced with whatever is relevant for the item. For example, a consumable item will have `heroic:crafting:item:trait:consumable` as a roll option.

## actions

Heroic Crafting adds many actions and most (if not all) of them have associated roll options:

| Action                    | RollOption                |
| ------------------------- | ------------------------- |
| Begin a Project           | `action:begin-project`    |
| Craft a Project           | `action:craft-project`    |
| Salvage an Item           | `action:salvage-item`     |
| Forage Crafting Resources | `action:forage`           |
| Savvy Teardown            | `action:savvy-teardown`   |
| Instant Crafting          | `action:instant-crafting` |

## Other

There are some rollOptions that don't into any of the above categories, they will be listed below along with their use

| RollOption  | Use                                                                          |
| ----------- | ---------------------------------------------------------------------------- |
| `specialty` | Added whenever specialty crafting (or seasoned) is used as part of an action |
