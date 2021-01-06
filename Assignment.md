YCPL differentiates variable assignments by `move`, `copy`, and `deepcopy`.

## Move

Equivalent to C++'s `std::move()`.  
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

## Deepcopy