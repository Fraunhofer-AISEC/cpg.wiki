We want to create a way to create "rules" or "checks", that check for certain patterns in the code. Therefore we need to decide, if we want to have a "algorithmic" or a "descriptive" way to declare such as check.
}


# Out of bounds exception

```
for all nodes that are array_subscription_expressions, there must be: |array.index| < |array.capacity|
```