# Software Construction, Spring 2024
2024-04-08 - Week 02 - Morning

[Back to Software Construction, Spring '24]()
[Link to 2024-04-01 Afternoon](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/SC%E2%80%9024sp%E2%80%902024%E2%80%9004%E2%80%9001%E2%80%90Afternoon)

* [Ownership, Rust Book Chapter 4](https://rust-book.cs.brown.edu/ch04-00-understanding-ownership.html)
* [Modules, Rust Book Chapter 7](https://rust-book.cs.brown.edu/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)

* Tic-Tac-Toe Solver
  * A First Pass at a Guessing Game
  * Abstractions: Board, Move, Player, Cell
    * `Board::make_move`
    * `list_moves`
  * Specification: How to use and combine the above
    * enumerate and try moves, check their optional error results

## Abstraction

Kinds of abstraction

* (Typed) parameters for functions
* Typed generics for containers / functions
* Hiding data / function representation behind an interface
* Common parent for inheritance

