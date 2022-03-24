We want to create a way to create "rules" or "checks", that check for certain patterns in the code. Therefore we need to decide, if we want to have a "algorithmic" or a "descriptive" way to declare such as check.
}

Syntax explanation: `|x|` means, that `x` should be "resolved", either through constant propagation or other fancy algorithms.


# Array out of bounds exception

Part of: CWE XXX

```
for all nodes(array_subscription_expression): |max(array.index)| < |min(array.capacity)|
```

# Null pointer exception

```
for all nodes(n: has_base()): |node.base| != null
```
