# jlox

A tree-walk interpreter for the Lox language, written in Java.

Throughout this project I am going to be following the book: [Crafting Interpreters](https://craftinginterpreters.com/) by Robert Nystrom.

## Running

Compile from the project root:

```bash
javac -d out jlox/*.java
```

Start the REPL (type Lox code line by line, Ctrl+D to exit):

```bash
java -cp out jlox.Lox
```

Run a Lox file (feel free to use any of my tests):

```bash
java -cp out jlox.Lox <file_name>
```

## Progress

- [✅] Chapter 4: Scanning
- [✅] Chapter 5: Representing Code
- [✅] Chapter 6: Parsing Expressions
- [✅] Chapter 7: Evaluating Expressions
- [✅] Chapter 8: Statements and State
- [✅] Chapter 9: Control Flow
- [ ] Chapter 10: Functions
- [ ] Chapter 11: Resolving and Binding
- [ ] Chapter 12: Classes
- [ ] Chapter 13: Inheritance

## Notes

### Visitor Pattern

A **visitor** is just a class for one operation, and each method in it is how we handle the operation for that one type. Each type has an `accept` that calls its own method on whatever visitor we feed into it.

This allows us to add new operations quickly without having to touch any of the type classes.

However, it becomes a pain when adding new types as we would have to implement a new method for that type in every existing visitor.

---

### How to connect Lox's dynamic typing and Java's static typing

We can represent Lox's values using java's `Object` class as every boxed type extends it and the object's type is checked at run time.

This means that we can use `instanceof` to figure out whether `+` should add the two values together or concatenate them for example.

| Lox type | Java representation |
| -------- | ------------------- |
| number   | `Double`            |
| string   | `String`            |
| boolean  | `Boolean`           |
| nil      | `null`              |

Working with a Lox value:

1. **Store** it as a Java `Object`
2. **Check** its real type at runtime using `instanceof`
3. **Cast** it to that type so Java lets us use it e.g. `(double)right`
4. **Guard** the cast: before casting, check the type and throw a Lox `RuntimeError` if it's wrong, e.g. `-"hi"` gives "Operand must be a number." with a line number instead of crashing Java with a `ClassCastException`

---

### Truthiness

- `false` and `nil` are falsy
- everything else is truthy, including `0` and `""`

---

### Scope and Environments

An `Environment` is a map of variable names to values. Each `{ }` block creates a new one that holds a reference to its parent (the scope it sits inside), forming a chain:

```
[ block ]  →  [ outer block ]  →  [ global ]
```

- **Declaring** (`var a = 1;`) always creates the variable in the current scope
- **Reading** (`a`) starts at the current scope and walks up the chain until it finds the name
- **Assigning** (`a = 2;`) walks up the same way, and updates the first one it finds
- If the name isn't found anywhere in the chain, it's a `RuntimeError`

When a block ends, we go back to using its parent environment, so the block's variables are gone.

---

### Shadowing

Shadowing is when an inner scope declares a variable with the same name as one in an outer scope. The inner one hides the outer one until the block ends:

```
var a = "outer";
{
    var a = "inner";
    print a; // inner
}
print a; // outer
```

This works because the lookup stops at the first match, so it never reaches the outer variable. The outer variable is hidden, not changed.

---

### Desugaring

**Syntactic sugar** is syntax that makes code nicer to write but doesn't add anything new.

**Desugaring** is turning the syntactic sugar into simpler syntax the interpreter already supports.

`for` loops are sugar for a `while` loop, so there is no `Stmt.For`. The parser turns this:

```
for (var i = 0; i < 3; i = i + 1) print i;
```

into this:

```
{
    var i = 0;
    while (i < 3) {
        print i;
        i = i + 1;
    }
}
```

We start off with just the real body, then wrap it with the increment so it always runs at the end of each iteration, then wrap it inside a while loop with the condition, and then wrap that in a block with the initializer to create the scope.

This means the interpreter needed no changes to support `for` loops.

### Function Environments

We create a new environment when a function is **called**, not when it's declared, because otherwise recursion wouldn't work. If every call shared the same environment, each call would overwrite the values of the one before it, and we wouldn't be able to keep track of anything.

```
fun count(n) {
    if (n > 1) count(n - 1);
    print n;
}
count(3); // 1, 2, 3
```

Each call has its own `n`. With one shared environment, this would print 1, 1, 1 instead.
