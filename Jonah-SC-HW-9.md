# Reading and Quizzes

## Rust Book Ch. 16

### 16.1

<img width="723" alt="Screenshot 2024-05-29 at 6 39 38 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/a4dd73c0-fbaa-4326-a7d7-96f2e0abf166">

When used with closures, the move keyword passes the variables in the environment to the closure by value, so the value of n in the outer scope remains unaffected by modifications made in any child threads.

<img width="716" alt="Screenshot 2024-05-29 at 6 39 57 PM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/130786960/01301c87-8bf2-404c-aa04-85a724dd3cfb">

Threads in Rust require that objects used in threads live for as long as the thread might exist. A variable initialized in a function scope is automatically uninitialized once execution leaves that scope, and so accessing v (which has a lifetime limited to the end of main()) in the child thread causes a compilation error.

### 16.2 

## Rust Book Chapter 17

# Rustlings

# RustWASM Game of Life



