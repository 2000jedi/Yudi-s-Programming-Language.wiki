YCPL differentiates variable assignments by `move`, `copy`, and `deepcopy`.

## Move

The move operator symbol is `=`. It is equivalent to C++'s `std::move()`.
Value ownership will be transfered from one variable to another.
The right-hand side variable would be unavailable after a move.

### Syntax and Example
    Class myClass {
        // omits definition
    }

    var a : myClass = myClass(1,2);
    var b : myClass;
    b = a;     // transfer ownership from variable a to b.

    b.print(); // output : 1 2
    a.print(); // error  : no value is associated with variable `a`.

## Copy

The copy operator symbol is `:=`. It must be applied when right-hand side of the copy is a variable.
When copy is applied on temporary right-hand side value, an `InterpreterError()` would occur,
and the operator must be substituted by a move.

### Syntax and Example
    var a : myClass = myClass(1,2);
    var b : myClass;
    b := a;     // variable a and b refer to the same object.

    b.print(); // output : 1 2
    a.print(); // output : 1 2

## Deepcopy