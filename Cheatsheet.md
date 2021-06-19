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
putStrLn (inc TWO) # function call is left-associative; `a b c d` should be grouped as `(((a b) c) d)`
putStrLn $ inc TWO # you can use $ for the breaking the associativity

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

### Operator Cheatsheet Table

Precedence changed by the first character of the operator.
Top applied first, bottom applied last.

- $
- *, /, %
- +, -
- :
- =, !
- <, >
- &
- ^
- |

Associativity changed by the last character of the operator.
Listed below should have right-associativity, and others have left-associativity.

- :, $