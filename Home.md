# Data Structure Templates

## Goals
* Implement modern c++ concepts in code
   * templates 
   * smart pointers
   * move semantics
   * std::expected (not part of the standard yet)
* Revise basic C++ OOP
* Learn about OOP design patterns
* Test Driven Development
   * Implement unit-tests using Google Testing framework

> This wiki serves as a resource to add notes made during the learning process -- helpful for future reference.

## Notes

### Operator Overloads
* non-member operators
* conversion operators
* increment and decrement operators (pre & post inc/dec)

### Functors
Classes that behave like functions by overloading the `()` operator.

### Constructors
* default
* explicit (no implicit type conversions for one data parameter)
* copy constructor
* move default to private member for forcing custom constructor to be used (or delete it)

### Class Inheritance
* friendship
     * gives access to a class's private data members
* multiple inheritance
* polymorphism
     * virtual functions and overloading

### Smart Pointers
* unique ptr
     * cannot be copied -> only one copy exists at a time
     * create like any other template object
     * reset, move, release
     * cannot pass to a function by value
     * can pass to a function by reference
* shared ptr
     * basically a unique ptr that can be copied
     * has a reference count to keep track of ownership
* weak ptr
     * special case of shared ptr
     * not counted towards the reference count of the shared ptr
     * useful in cases where you may need a ptr that doesn't affect the lifetime of the resource it points towards
     * cannot be dereferenced without obtaining a shared ptr from it
     * used when you don't want/or need to break from a circular reference (to appropriately handle memory)
* custom deleter
     * used when you need to do more than just destroy the managed object

### Move Semantics
* lvalue
     * value that can only appear on the left side of an assignment operator
     * can appear on the right
* rvalue
     * can only be on the right side of an assignment operator
     * can be moved
     * `x = a + b` where `a + b` is a nameless or expiring value
     * `x = 42` where `42` is a literal value (also includes anything returned from a function that is not a reference)
* move constructor
     * `ClassX(ClassX &&) noexcept;` -> `&&` = rvalue reference
     * move assignment operator: `ClassX & operator=(ClassX &&) noexcept`;

### Lambda Functions
* an anonymous function with the ability to refer to identifiers outside of its own scope
* a lambda fn creates a closure
     * when you assign or pass a lambda, you're passing a closure
note: a closure is an encapsulated block of code
* syntax:
     * `[<capture>](<params>) -> return_data_type`
     * examples:
            ```
            [](const char & c) -> char {
               <fn_body>
            }
            ```
            capture 'captures' a reference to a variable the fn needs access to
     * lambda capture  
             * `[var]`        = capture var by value  
             * `[&var]`       = capture var by reference  
             * `[=]`          = capture all variables by value that are in the scope the lambda fn is contained in  
             * `[&]`          = capture all variables by reference  
             * `[&, var]`     = capture all by reference except capture var by value  
             * `[&var, var2]` = capture var by reference and var2 by value  

