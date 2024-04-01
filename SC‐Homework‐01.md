# Software Construction, Spring 2024
## Homework 01

### Setup

Follow this [Software Setup](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Rust%E2%80%90Setup) to get a working GitPod workspace on a school computer, or your own personal laptop.

### Reading

Read and do the exercises in The Rust Interaction Book for the first four chapters:

[Rust Book: Chapter 01 - Getting Started](https://rust-book.cs.brown.edu/ch01-00-getting-started.html)

[Rust Book: Chapter 02 - Guessing Game](https://rust-book.cs.brown.edu/ch02-00-guessing-game-tutorial.html)

[Rust Book: Chapter 03 - Concepts](https://rust-book.cs.brown.edu/ch03-00-common-programming-concepts.html)

[Rust Book: Chapter 04 - Ownership](https://rust-book.cs.brown.edu/ch04-00-understanding-ownership.html)

### Rustlings

In your GitPod workspace, change into the `sc-24sp/rustlings` directory and run the command

```
rustlings watch
```

You can open another terminal and change to the same `sc-24sp/rustlings` directory to run the command

```
rustlings hint <exercise_file_name>
```

as needed.

As shown in the screenshot below, complete the Rustlings exercises by typing into the files
* `00-intro`
* `01-variables`
* `02-functions`
* `03-if`
* `04-primitive-types`
* `05-vecs`
* `06-move-semantics`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/03705dd6-24e6-435d-8ad8-5c7c85baf6d9)

In GitPod, your files are autosaved as you type, and the `rustlings watch` terminal will automatically recompile
and let you know whether your current exercise file is complete, or the compile error in the next file if you remove the
comment line `// I AM NOT DONE`

Do not add or commit 

### Git-Tac-Toe

With a partner, play a tic-tac-toe game by editing text files in one of the `game-xx` repositories following the instructions below.

1. Both partners should sit at neighboring computers and both login, starting up their GitPod workspaces or development environment.
1. If one or both partners doesn't have a GitPod account yet, 
1. Decide which of you will be `X` or `O`. Flip a coin to decide who will go first (call them Partner 1, and the other Partner 2)
1. In lab, you'll be randomly assigned one of the `game-xx` repositories by Winston or Paul, where `xx` will be a number from `01` to `15`
1. In GitPod, change to the corresponding directory
```
cd sc-24sp/git-games/game-xx
```
1. Repeat until one Partner has won. Keep track of your moves starting with Move 1.
   a. Partner 1, on their dev environment, will `git pull` to retrieve any changes (usually in `game.txt`), and merge any conflicts.
   b. Partner 1 will then edit the file `game.txt` by placing their move `X` or `O`.
   b. Partner 1 will commit and push their move on `main` branch to the remote repo.
      * `git add -u .`
      * `git commit -m "Make move <i>."
      * `git push`
   a. Partner 2, on their dev environment, will `git pull` to retrieve any changes (usually in `game.txt`), and merge any conflicts.
   c. Partner 2 will then edit the file `game.txt` by placing their move `O` or `X`.
   b. Partner 2 will commit and push their move on `main` branch to the remote repo.
      * `git add -u .`
      * `git commit -m "Make move <i>."
      * `git push`


### Code Interview

In any Monday afternoon session, see Paul to discuss the exercises above and let him know where you are stuck.
Use the same browser (school computer or your own laptop) where you solved the exercise in order to save your answers.