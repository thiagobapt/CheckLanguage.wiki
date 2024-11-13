# Writing code in Check Lang

## Naming rules

Names must start with a letter and can only contain letters, numbers and underscores. This language is case sensitive and there is no limit to a name length.

## Variable declaration and assignement

Variables are declared following this syntax `"var" name "=" expression ";"`. For example: `var example = 1;` or using an expression `var example = 2 * (3 - 4);`

You can assign a new value to a variable following this syntax `name "=" expression ";"`. For example `example = 2;` or using an expression `var example = 10 + (2 * 3);`

## If statements

In Check Lang, an If Statement is writting following this syntax `"if" "(" condition ")" "{" code "}" ( "else" "{" code "}" )?`.
The Else Statement is optional.

Here are some examples of an If Statement:

```
var a = 10;
var b = 2;

if(a > b) {
  printLn("a is bigger than b")
} else {
  printLn("a is smaller than b")
}

if(a == (b * 5)) {
  printLn("b is 5x smaller than a")
}

```