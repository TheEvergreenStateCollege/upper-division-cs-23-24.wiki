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
[dev diary guidelines]().

This will be asked for as part of SC Homework 02, and help other teams continue your
work when we switch prototypes.

## Type in Files

Choose a driver who will type the code in their preferred development environment,
while the navigator reads out code from the screenshots below.

Feel free to pause and ask questions and discuss anything that seems interesting
or unclear (or both) about the code and Rust.

## `moves/`

### `mod.rs`

<img width="741" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/bd40c2c9-b964-44b2-8a8f-0c6c1bd47d7f">

### `ranker.rs`

Empty for now.

## `types/`

### `board.rs`

<img width="570" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/1219f606-8be9-48f4-8750-86f3c5e571f0">

The `impl Board<'static'>` at the bottom in gray is not to be typed in.
That was added by `rust-analyzer`.

Switch drivers and navigators here.
This is roughly the halfway point.

### `mod.rs`

<img width="448" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/abf48745-cbcd-4179-9c93-9af8805f8aaa">

## `validators/`

### `mod.rs`

<img width="462" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/851519ec-b227-4e2f-8f7e-5bb37a3dc4d4">

## `lib.rs`

<img width="142" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/6476b231-697c-474f-895d-0abc2381ea39">


## `main.rs`

<img width="497" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/7704b92c-630c-47cd-91ce-b24eda7f1bc4">

