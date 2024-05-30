# Reading and Quizzes

## Chapter 5

<img width="661" alt="Screenshot 2024-05-29 at 11 18 09 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/319ecd40-7b61-469f-8409-c57d505bf1d3">

The `..` operator copies field values from one struct into another being initialized, excluding whatever fields are already assigned values. Because these are copied and not borrowed the second increment of `a.x` has no effect on `b.x`.

<img width="669" alt="Screenshot 2024-05-29 at 11 20 08 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/8c06919b-64d3-4835-a505-46354a7202bb">

`p.y` and `p.x` refer to different objects, so each can be modified using multiple mutable references.

<img width="665" alt="Screenshot 2024-05-29 at 11 23 30 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/c4f69475-2580-40ff-bfee-3775cf3f1881">

On line 13, `rect1` is moved when passed to the `area()` function, so its fields cannot be accessed on the next line which prints their values.



## Chapter 6

## Chapter 7

