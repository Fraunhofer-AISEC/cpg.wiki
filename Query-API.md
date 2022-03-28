We want to create a way to create "rules" or "checks", that check for certain patterns in the code. Therefore we need to decide, if we want to have a "algorithmic" or a "descriptive" way to declare such as check.


Syntax explanation: `|x|` means, that `x` should be "resolved", either through constant propagation or other fancy algorithms.

The following examples check that no such bug is present.

# Array out of bounds exception

Part of: CWE XXX

```
forall (n: ArraySubscriptionExpression): |max(n.index)| < |min(n.array.capacity)|
```

# Null pointer exception

```
forall (n: Node): n.has_base() => |n.base| != null
```

# Memcpy too large source (Buffer Overflow)

```
forall (n: CallExpression): n.invokes.name == "memcpy" => |sizeof(n.arg0)| < |sizeof(n.arg2)|
```

# Division by 0

```
forall (n: BinaryOperator): n.op == "/" => not exists n.rhs == 0
```

# Integer Overflow/Underflow

For assignments:
```
forall (n: BinaryOperator): n.op == "=" => |max(n.rhs)| < |max_size(n.type)| land |max(n.rhs)| > |min_size(n.type)|
```
For other expressions, we need to compute the effect of the operator