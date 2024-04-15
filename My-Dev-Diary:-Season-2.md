## Apr 15, 2024
Questions
1) If a value is Copyable (implementing the Copy trait) or is a primitive type, can it always be *moved* (ownership can be transferred in a function call)? primitive types like i32 are inherently copyable
I don't think they're inherently the same, since copying is just giving the variable a reference, and moving is changing ownership. It can be transferred in a function call but that doesn't mean they're the same as Copying

2) Can we fix the Move/Copy error by passing a reference, "borrowing" ownership, and then returning it to the caller?
I think so, we can technically "borrow" ownership for this

3) If so, how would you change the code below to use references?
Change the argument in line 38 and use shadow in the function to assign a different variable