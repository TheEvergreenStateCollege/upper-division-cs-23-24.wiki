# Reading
## Chapter 10 - Generic Types, Traits and Lifetimes

generics
an abstract stand in for concrete types or other properties <br>
Q. What is a concrete type? <br>
A. <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/1c68c696-de8f-4525-980b-166743e21e01)

"Generics allow us to replace specific types with a placeholder that represents multiple types **to remove code duplication**."

generic type T as parameter, and notice syntax after function name. Also returns generic type T: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/58c167bb-ab4b-4ad0-8052-16fca3e2d0f2) <br>

You can implement functions for specific types: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/41630c82-6dcf-4c61-9a59-415876356eed) <br>
important to note: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6e032007-e181-4f7f-a546-0a5de1d7ccdd)

### performance
generics don't affect run time performance because Rust uses _monomorphization_ which turns generic code into concrete code during compile time. <br>
Would this affect compile time? <br>

### 10.1. Generic Data Types

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6627a9e9-5be3-4355-8976-a4706d462df4) <br>

I can't explain this one. It's a logical problem, where the only possible function is the identify function. <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/506602ca-f3a7-4f02-9040-12e81597db82) <br>
so basically, Rust doesn't assume anything about the types so the only operation it can do is return whatever value is passed to it

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/8e04fa6e-7809-4c61-97eb-92fd455257f4) <br>

we pass the address a slice, from an array of integers. And then try to convert the integers to a string, but because it is generic we don't know it is an integer, and therefore aren't able to convert to a string. In other words we cannot assume that the passed integer slice has the ToString **trait**, which allows us to convert from int to string. <br>
so i.e. when working with generic types we need to specify the type otherwise Rust won't be able to access the type traits

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/acb2946c-9cda-4abd-a209-7c3255666319)

rust doesn't know which version of function f to call because f doesn't take any arguments to specify. <br>

### 10.2. Traits: Defining Shared Behavior
Traits provide functionality for a particular data type, but also traits can be shared. <br>

traits can be thought of as the functions that can be called on the type, for example: <br>

an integer can be converted to a string by calling the to_string function:  5.to_string() -> "5"

We can declare our own traits: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/8db60038-7dc5-4ecd-a1a3-768e852502dc)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/76555d50-ad45-424c-b1cf-e3cdb2493181) <br>
summary is the name of our trait

Using traits: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/ef3125eb-16a7-4f07-9a60-dd89a7d5d63b) <br>
in this picture ^^ we import the traits

then we can use the traits on the types we defined them for: <br>
println!("1 new tweet: {}", tweet.summarize());

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/48505134-d312-4c2e-ba3f-38a167772feb) <br>
I'm not sure what this means exactly, but I'll leave it here. <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/18a043cb-6dcb-49e1-ae57-afdb1f295ef2) <br>
so basically, to implement a trait on a type, the trait or the type needs to be local to the crate

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/4dc7c99c-0c6f-4d8c-8be3-34be0e318e1d) <br>
for the first question, the program does compile because our trait is local<br>
the make_noise function has a specific definition for the type Dog, but not for cat, so cat uses the generic function

here is the second question: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/d0a32f34-2549-4250-b5d7-478bbebc87ac) <br>
the only option not selected is an external type and an external trait. At least one of them needs to be local.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/818607e6-0a67-4bb2-9190-513da9fa3fdd)

basically we can specify the traits for a parameter type. For example, we have to specify the type of a parameter, and it's the same with generic types, but now we can specify that only when a type with matching traits is passed will it satisfy the parameter type

Quiz 2: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/69b1080e-66f9-474f-ab45-655f89448b30) <br>
Why does it make a difference to change the return type to T? <br>
So basically, we know that the type passed to the function implements display, but we don't know if it implements .push_string. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/24592a16-7ac6-4eb2-ac5f-7d61c2519480) <br>
whatever type is passed as an argument must be able to call .clone() and also must be able to be displayed i.e. printed, so the parameter needs to contain the traits clone + display

### Validating References with Lifetimes
every reference has a lifetime, which is the scope that the reference is valid

Dangling References -- when a program references data other than the data it intends

i.e. if something goes out of scope and we try to reference it, it will no longer be valid

Rust uses something called a borrow checker to see if a reference has gone out of scope.

Lifetime parameters have an apostrophe. For example: &'a i32

<img width="687" alt="Screen Shot 2024-06-18 at 5 28 38 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/42aa0178-0dd2-4e7d-b41f-0345b0d1ecc7">

notice that both the x and y parameters, and the return type, share 'a (the same lifetime). I think this means that the lifetime of x and y are the same as the return value. I'm assuming this means that x and y are still in scope when the return value is returned?

Note!!! <br>
<img width="687" alt="Screen Shot 2024-06-18 at 5 34 29 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/4b021342-80e3-4d45-90d1-3e94efa0d943">

so basically, we aren't creating lifetimes, but we are insuring that the parameters we pass to functions have matching lifetimes so the function doesn't reference out of scope data

life time is equal to the argument with the shortest lifetime passed to a function

a static lifetime ('static) means that a reference lives as long as the program. String literals have a static lifetime by default

<img width="682" alt="Screen Shot 2024-06-18 at 5 55 35 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/d2b5aff4-3a4f-40be-8bc6-013825092c6e">

<img width="682" alt="Screen Shot 2024-06-18 at 5 56 26 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/3352669d-2d78-4c9b-91c8-20b1df5ca76f">

It doesn't compile because y will go out of scope because it doesn't have the same lifetimes as the return value

<img width="682" alt="Screen Shot 2024-06-18 at 6 02 20 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/61cf6877-43dc-4d65-857d-fc11d398084f">

<img width="682" alt="Screen Shot 2024-06-18 at 6 07 55 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0a850d02-8dfe-4ae8-a26c-b317c1ac9604">

because there is only a single input, the return value is given the same lifetime. This is rule 1.

<img width="663" alt="Screen Shot 2024-06-18 at 6 08 57 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/2d0cbed9-b2f3-4a53-ab5e-d08cefa7acff">

I don't understand this one, but it says Rust won't compile because it's ambiguous whether the reference @Foo refers to the field bar, or the struct Foo. So does this mean that structs and the fields within a struct have separate lifetimes.

<img width="675" alt="Screen Shot 2024-06-19 at 3 34 30 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/8f88fca2-cdc7-48b7-bfe3-6b7a03b84971">

attributes -- meta data about pieces of code

we add #[test] to change a function into a test function

run tests using: cargo test

Macros: <br>
assert! checks if a condition is true<br>
panic! prints out an error message and ends the program? <br>
assert_eq! checks if the value returned from a function is equal to a value <br>
assert_ne!

<img width="676" alt="Screen Shot 2024-06-19 at 3 57 27 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0b8e2491-e887-46e3-adfd-3c5f0063650a">

Tests run parallel using multi threading

if we set the number of threads to 1, then the tests one at a time

if we want to run only a subset of the tests then we can specify which tests to run as arguments to cargo test. For example: cargo test one_hundred <br>
in this example, only the function named "one_hundred" is tested. 

### Game Of Life:
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/23d30119-91de-491c-9c3c-5846c8fb625e)

