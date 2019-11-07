- Functional Programming -

Functioning programming is a way to build structure and element of a computer program.

Some fundamental concepts include:

Pure functions -  which returns the same result if given the same arguments.
Immutability - If data is immutable, its state cannot change after creation.
Referential transparency - literally put -->>> "pure functions + immutable data = referential transparency"
* an example of referential transparency is -->>> sum(3, sum(5, 8)); *

Higher-order functions - takes one or more functions as arguments

Some other functions or subsets include filter, map and reduce.
________________________________________________________________________

A promise object represents completion or failure of an operation.

A promise is usually in one of the 3 states -->>> pending, full-filled or rejected.
Syntax for a promise is -->>> new Promise(executor);
