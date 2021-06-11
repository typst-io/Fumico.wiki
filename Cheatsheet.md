## Literal

```fmc
# Integer
10, 20, 30, 40
# Decimal
1.0, 2e1, 0.3, 3E-1
# String
"Hello, world!\n"
```

## Function and Operator

```fmc
# Normal Function
TWO = 2
inc a = a + 1
putStrLn (inc TWO)

# Prefix Operator Function
prefix + a = ...
+a, -a, !a # syntax sugar for `prefix + a, prefix - a, prefix ! a`
# Infix Operator Function
infix && a b = ...
a && b, a * b # syntax sugar for `infix && a b, infix * a b`
# Postfix Operator Function
postfix ? a = ...
a? // syntax sugar for `postfix ? a`
```