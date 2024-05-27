# Software Construction, Homework 08

(Total 106 points)

## Part 1. Reading and Quizzes (20 points)

10 points per chapter.

Read and do the exercises in The Rust Interaction Book for these two chapters:

* [An I/O Project: Building a Command Line Program](https://rust-book.cs.brown.edu/ch12-00-an-io-project.html#an-io-project-building-a-command-line-program)
* [Functional Language Features: Iterators and Closures](https://rust-book.cs.brown.edu/ch13-00-functional-features.html#functional-language-features-iterators-and-closures)

## Part 2. Rustlings (36 points)

3 points per exercise.

In your GitPod workspace, change into the `sc-24sp/rustlings` directory and run the command

```
rustlings watch
```

You can open another terminal and change to the same `sc-24sp/rustlings` directory to run the command

```
rustlings hint <exercise_file_name>
```

as needed.

As shown in the screenshot below, complete the 7 Rustlings exercises by typing into the files
* `16_lifetimes`
* `17_tests`
* `18_iterators`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/03705dd6-24e6-435d-8ad8-5c7c85baf6d9)

In GitPod, your files are autosaved as you type, and the `rustlings watch` terminal will automatically recompile
and let you know whether your current exercise file is complete, or the compile error in the next file if you remove the
comment line `// I AM NOT DONE`

Do not add or commit your `rustlings` work. The `rustlings` directory is `gitignore`'d.

## Part 3. Rustwasm Game of Life (50 points)

Our main project for the remainder of the quarter will be implementing Conway's Game of Life, 
a cellular automata simulation and pixel art experience.

For this homework, read through [the Rustwasm Book's tutorial](https://rustwasm.github.io/docs/book/game-of-life/introduction.html) including up to Sections 4.5, 4.6, 4.7
as shown in the screenshot below.

<img width="244" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/db450211-059e-436e-969a-512ccb1f9c09">

In your local copy of the class monorepo `upper-division-cs`, use you personal assignments directory
that you created [in the previous assignment]().

```
cd <repo_dir>/sc-24sp/assignments/<your_github_usernames>/wasm-game-of-life
```

### Additional Setup

The following manual configuration steps are needed to do this lab in this GitPod environment,
following the steps in [wshine's dev diary]().

You may need it on your local laptop as well. Note that the Rustwasm software relies on a
very old version of Node (Node v14) which in turn relies on an older version of Python (3.10).
You may choose to use GitPod for this lab for this reason.

1. Source and install Node Version Manager as the `gitpod` user (it's important not to run this as root, as it's designed to be a single-user installation and not system-wide)
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```
2. Install Node v14
```
  . ${HOME}/.nvm/nvm.sh; nvm install v14
```
3. Install `cargo-generate` as in the Rustwasm book
```
cargo install cargo-generate
```

Follow the instructions in the Rustwasm Book's setup, including running `cargo generate`.

This part of the homework is complete when you complete the following five parts,
including dev diary entries, which should include code snippets and screenshots
similar to those shown below.

At the end of each work session, and for your homework submission, commit and push using our [Git Workflow](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/GitWorkflow).

[Create a dev diary here](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki#developer-diaries) if you don't have one first, and link to a page or section called `## <today's date> <yourusername>-SC-HW-08`

* 10 points for committing code that solves equivalent problems to Section 4.5 (testing)
* 10 points for committing code that solves equivalent problems to that in Section 4.6 (debugging)
* 10 points for adding a screenshot to your dev diary similar to the below

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/a113bcb9-2e8d-4c70-bd06-0dfe2ebf1599)

* 10 points for committing code that solves equivalent problems to that in Section 4.7 (interactivity)
* 10 points for doing exercises in Secton 4.7 and describing in a dev diary entry.

<img width="798" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/adac648e-5082-48ee-825e-b568bc854254">

Document any challenges or successes you experience as you complete the Rustwasm Game of Life above.