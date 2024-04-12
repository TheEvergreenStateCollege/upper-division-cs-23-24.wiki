# Software Construction, Spring 2024
2024-04-08 - Week 02 - Afternoon

[Back to Software Construction, Spring '24]()

[Link to 2024-04-01 Afternoon](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/SC%E2%80%9024sp%E2%80%902024%E2%80%9004%E2%80%9001%E2%80%90Afternoon)

## Goal

* Get paired up randomly with a classmate and a `prototype-xx` where `xx` is from `00` to `15`
* Open up your GitPod workspace for `upper-division-cs` monorepo on `main` branch or use your local laptop.
* Create a directory for your prototype
```
cd <monorepo_dir>
mkdir -p sc-24sp/prototypes/
cd sc-24sp/prototypes
cargo new prototype-xx
```

* Type the tic-tac-toe solver from this morning by creating empty files and directories in your `src` folder according to this tree

<img width="222" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/8691e360-162b-4e90-8601-e44d119ddd20">

and filling them in with screenshots from below.

Feel free to improve and refactor any of the code as you go along to use
more idiomatic Rust and best programming practices.

As you go along, please document your work for this prototype in a `README.md` file using
[dev diary guidelines](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki#developer-diaries).

This will be asked for as part of SC Homework 02, and help other teams continue your
work when we switch prototypes.

## Type in Files

Choose a driver who will type the code in their preferred development environment,
while the navigator reads out code from the screenshots below.

Feel free to pause and ask questions and discuss anything that seems interesting
or unclear (or both) about the code and Rust.

### `moves/`

#### `mod.rs`

<img width="741" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/bd40c2c9-b964-44b2-8a8f-0c6c1bd47d7f">

#### `ranker.rs`

Empty for now.

### `types/`

#### `board.rs`

<img width="570" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/1219f606-8be9-48f4-8750-86f3c5e571f0">

The `impl Board<'static'>` at the bottom in gray is not to be typed in.
That was added by `rust-analyzer`.

### Switch Driver and Navigator

The driver should add, commit, push, create a pull request, and merge according to our [Git Workflow](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/GitWorkflow#git-workflow).

Switch drivers and navigators here.

This is roughly the halfway point.

The new driver will pull from `main` on their preferred development environment, and the new navigator
will read to them the remaining files.

#### `mod.rs`

<img width="448" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/abf48745-cbcd-4179-9c93-9af8805f8aaa">

### `validators/`

#### `mod.rs`

<img width="462" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/851519ec-b227-4e2f-8f7e-5bb37a3dc4d4">

### `lib.rs`

<img width="142" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/6476b231-697c-474f-895d-0abc2381ea39">


### `main.rs`

<img width="497" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/7704b92c-630c-47cd-91ce-b24eda7f1bc4">

## Run the Tic-Tac-Toe solver

Build and run your project to uncover any typos, logical errors, or other learning opportunities.

```
cargo build
cargo run
```

Play a game of tic-tac-toe to try and make sense of how the console input and output
relate to the code that you just typed.
It will look similar to this game transcript from class this morning

```
Board { cells: [[None, None, None], [None, None, None], [None, None, None]], next_to_move: O }
Input your move as a tuple: (y,x) where x,y are 0 1 2: 
1,1     
Input your move as a tuple: (y,x) where x,y are 0 1 2: 
(1,1)
Board { cells: [[None, None, None], [None, Some(O), None], [None, None, None]], next_to_move: X }
Board { cells: [[None, Some(X), None], [None, Some(O), None], [None, None, None]], next_to_move: O }
Input your move as a tuple: (y,x) where x,y are 0 1 2: 
(2,2)
Board { cells: [[None, Some(X), None], [None, Some(O), None], [None, None, Some(O)]], next_to_move: X }
Board { cells: [[None, Some(X), Some(X)], [None, Some(O), None], [None, None, Some(O)]], next_to_move: O }
Input your move as a tuple: (y,x) where x,y are 0 1 2: 
(0,0)
Board { cells: [[Some(O), Some(X), Some(X)], [None, Some(O), None], [None, None, Some(O)]], next_to_move: X }
Board { cells: [[Some(O), Some(X), Some(X)], [Some(X), Some(O), None], [None, None, Some(O)]], next_to_move: O }
diag1 was winning
🏆 GAME WON 🏆 
 by O
```

## Make Progress on Solver

### Switch Driver and Navigator

The driver should add, commit, push, create a pull request, and merge according to our [Git Workflow](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/GitWorkflow#git-workflow).

Switch drivers and navigators here.

The new driver will pull from `main` on their preferred development environment, and the new navigator
can look up documentation or help guide the discussion.

* [Rust Interactive Book](https://rust-book.cs.brown.edu/)
* [Rust-by-Example](https://doc.rust-lang.org/rust-by-example/)

Your goal this afternoon, and part of SC Homework 02, is to make progress on improving and refactor your assignment prototype
to fix these two issues:

### Issue 1: Illegal Moves Shouldn't Confuse Whose Turn is Next
* Illegal moves cause the solver to misunderstand whose turn is next. You should handle these two kinds of illegal moves:
  * Unparseable moves from the human player
  * Either human or solver trying to make a move on a board cell that is not Empty.

### Issue 2: Solver Should Rank Moves According to Preventing a Win

The overall goal is complete the solver so that it either always draws against a human player,
or wins if a win is possible when the human player deviates from the optimal strategy.

You have complete freedom to modify the code, introduce new modules and functions, to solve this problem.

Here is one suggested approach

#### Suggestion 1: Rank Moves According to Closeness to a Win Condition

In `validators/mod.rs` we have a function that checks for all known
win conditions on a tic-tac-toe board.

If we express these win conditions as a `Vec` of `Set`s of three `Move`s,

```
let win_
```

then we can make use of this `Vec` of `Set`s in two ways.

1. We can directly compare a current board if it contains the `Move`s of a `Set` all matching the same player,
and return a win in a more uniform way than checking columns three down first, rows three across first, etc.
2. We can measure how close each 

As discussed in class, no matter which player goes first,
it should always be possible for the other player to end the game in a draw or a win.

To make progress in this direction, add in `ranker.rs` with a pub function that
takes in a board, and all available moves (created from `list_moves` in `crate::moves::enumerator` module)
and returns a new 

```
pub fn ranked_moves_iter(board: &Board, move_list: &Vec<&Move>) -> Iter
```