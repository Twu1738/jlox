# jlox

A tree-walk interpreter for the Lox language, written in Java.

Throughout this project I am going to be following the book: [Crafting Interpreters](https://craftinginterpreters.com/) by Robert Nystrom.

## Progress

- [✅] Chapter 4: Scanning
- [✅] Chapter 5: Representing Code
- [ ] Chapter 6: Parsing Expressions
- [ ] Chapter 7: Evaluating Expressions
- [ ] Chapter 8: Statements and State
- [ ] Chapter 9: Control Flow
- [ ] Chapter 10: Functions
- [ ] Chapter 11: Resolving and Binding
- [ ] Chapter 12: Classes
- [ ] Chapter 13: Inheritance

## Notes:

### Visitor Pattern

A **visitor** is just a class for one operation, and each method in it is how we handle the operation for that one type. Each type has an "accept" that calls its own method on whatever visitor we feed into it.

This allows us to add new operations quickly without having to touch any of the type classes.

However, it becomes a pain when adding new types as we would have to implement a new method for that type in every existing visitor.
