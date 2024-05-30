# Reading and Quizzes

## Chapter 5

<img width="661" alt="Screenshot 2024-05-29 at 11 18 09 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/319ecd40-7b61-469f-8409-c57d505bf1d3">

The `..` operator copies field values from one struct into another being initialized, excluding whatever fields are already assigned values. Because these are copied and not borrowed the second increment of `a.x` has no effect on `b.x`.

<img width="669" alt="Screenshot 2024-05-29 at 11 20 08 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/8c06919b-64d3-4835-a505-46354a7202bb">

`p.y` and `p.x` refer to different objects, so each can be modified using multiple mutable references.

<img width="665" alt="Screenshot 2024-05-29 at 11 23 30 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/c4f69475-2580-40ff-bfee-3775cf3f1881">

On line 13, `rect1` is moved when passed to the `area()` function, so its fields cannot be accessed on the next line which prints their values.

<img width="711" alt="Screenshot 2024-05-29 at 11 25 39 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/5d04e5a6-3c2e-416d-9dd8-3a48e4417bca">

The `debug` trait is used to display the value of structs to developers (just prints the values of its fields as a list). The `display` trait is implemented for specific structs to prettify their printing for an end-user.

<img width="696" alt="Screenshot 2024-05-29 at 11 33 32 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/72db36de-c7c1-491c-9ede-45d1388512a8">

When calling a method on a mutable reference Rust automatically calls the method with an immutable reference to self.

<img width="716" alt="Screenshot 2024-05-29 at 11 35 50 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/b8268fbe-e87e-4e7e-b3f4-fab917b1326d">

The `Point` object is consumed by the method when calling `incr_v1()` as the self parameter is not declared as a reference in the function's definition. `incr_v2()` is idiomatic Rust as it does not consume the object the method is called on.

<img width="667" alt="Screenshot 2024-05-29 at 11 38 39 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/96c240be-de49-4799-80e1-a5742132d697">

The `.0` syntax accesses the first field of a struct.

<img width="673" alt="Screenshot 2024-05-29 at 11 40 10 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/40ee5cec-7a6d-4356-a9fb-a9355c31b006">

The `get_x()` method implemented for `Point` borrows the `Point` object on which it's called, meaning that its fields cannot be dereferenced until the object is returned from the borrow.

## Chapter 6

## Chapter 7

