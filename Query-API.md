We want to create a way to create "rules" or "checks", that check for certain patterns in the code. Therefore we need to decide, if we want to have a "algorithmic" or a "descriptive" way to declare such as check.
}


# Array out of bounds exception

Part of: CWE XXX

```
for all nodes(array_subscription_expression): |array.index| < |array.capacity|
```

# Null pointer exception

```
for all nodes(n: has_base()): |node.base| != null
```
