# Rule Elements

This module adds 2 rule elements:

# Heroic Crafting - Modify Constant

Modifies a constant value

Schema:

```
{
    "key":"ModifyConstant",
    "constant": ...,
    "operation": ...
    "value": ...
}
```

`constant` has to be one of `"spendingLimit"`, `"batchSize"`, or `"rushCost"`

-   constant: "spendingLimit"
    -   operation: "multiply"
    -   operation: "divide"
        -   value: number
    -   operation: "add"
    -   operation: "subtract"
    -   operation: "downgrade"
    -   operation: "upgrade"
    -   operation: "override"
        -   value: UnsignedCoins
-   constant: "batchSize"
    -   operation: "multiply"
    -   operation: "divide"
    -   operation: "add"
    -   operation: "subtract"
    -   operation: "downgrade"
    -   operation: "upgrade"
    -   operation: "override"
        -   value: number
-   constant: "rushCost"
    -   operation: "downgrade"
    -   operation: "upgrade"
    -   operation: "override"
    -   operation: "and"
    -   operation: "or"
    -   operation: "nand"
    -   operation: "nor"
    -   operation: "xor"
    -   operation: "not"
        -   value: number

# Heroic Crafting - Modify Progress

Modifies the progress of an action, can be applied using predicates

Schema:

```
{
    "key":"ModifyProgress"
    "outcome": ...,
    "operation": ...
    "value": ...
}
```

outcome is an array which can contain the following value:

-   "criticalSuccess"
-   "success"
-   "failure"
-   "criticalFailure"

Operations

-   "multiply"
-   "divide"
    -   value: number
-   "add"
-   "subtract"
-   "downgrade"
-   "upgrade"
-   "override"
    -   value: UnsignedCoins

# Roll Options

<!-- #TODO List all the new heroic crafting roll options -->
