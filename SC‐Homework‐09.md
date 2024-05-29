# Software Construction, Homework 09

(Total 89 points)

[Create a dev diary here](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki#developer-diaries) if you don't have one first, and link to a page or section called `## <today's date> <yourusername>-SC-HW-09`

You will submit a link to this wiki page to the Canvas assignment.

This homework is complete when you complete the following parts and document them in your dev diary entry,
which should include code snippets and screenshots
similar to those shown below, taken from the computer that you work on and your own code.

## Part 1. Reading and Quizzes (20 points)

10 points per chapter.

Read and do the exercises in The Rust Interaction Book for these two chapters:

* [Fearless Concurrency](https://rust-book.cs.brown.edu/ch16-00-concurrency.html#fearless-concurrency)
* [Object-Oriented Programming Features of Rust](https://rust-book.cs.brown.edu/ch17-00-oop.html#object-oriented-programming-features-of-rust)

Take screenshots of your quiz answers and write a short discussion explaining your answers, adding them to your dev diary
entry for this homework.

## Part 2. Rustlings (9 points)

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
* `20_threads`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/03705dd6-24e6-435d-8ad8-5c7c85baf6d9)

In GitPod, your files are autosaved as you type, and the `rustlings watch` terminal will automatically recompile
and let you know whether your current exercise file is complete, or the compile error in the next file if you remove the
comment line `// I AM NOT DONE`

Do not add or commit your `rustlings` work. The `rustlings` directory is `gitignore`'d.

Take screenshots of your code, even if it doesn't pass tests, as long as you can write a short discussion
explaining your challenge, what you think may be happening when you run your code, or what the compiler
errors may mean. Add these to your dev diary entry for this homework.

## Part 3. Rustwasm Game of Life (60 points)

60 pts = 35 pts from Section 4.8 + 25 pts from Section 4.9

Our main project for the remainder of the quarter will be implementing Conway's Game of Life, 
a cellular automata simulation and pixel art experience.

For this homework, read through [the Rustwasm Book's tutorial](https://rustwasm.github.io/docs/book/game-of-life/introduction.html) including up to Sections 4.8 and 4.9.

<img width="217" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/a41fb97b-2755-4c74-9922-23542771ce14">

In your local copy of the class monorepo `upper-division-cs`, use you personal assignments directory
that you created in previous assignments.

```
cd <repo_dir>/sc-24sp/assignments/<your_github_usernames>/wasm-game-of-life
```

At the end of each work session, and for your homework submission, commit and push using our [Git Workflow](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/GitWorkflow).

### Section 4.8 - Profiling (35 points)

* 15 points for committing code that solves equivalent problems to Section 4.8 (profiling)
  * link to your pull request in your dev diary

* 5 points for adding a screenshot to your dev diary measuring your animation "framerate" before and after improving your drawing code, similar to the following

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/3431563d-1660-4bda-8c8e-4870a7a7333e)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/306432c1-94e6-4b45-8518-4ac76ebbd406)

* 5 points for adding a screenshot to your dev diary showing the output of `cargo bench` before and after optimizing your `Universe.tick` method

<img width="765" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/e82078ee-5f36-4a30-9bad-820729cd13c8">

<img width="771" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/96165f01-d499-4db8-99b6-ac28f90a4258">

* 10 points for committing code that solves the first two exercises at end of Section 4.8 (profiling)
  * and linking to your pull request in your dev diary

<img width="809" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/be5b12a3-b567-48f1-95c9-3757551a5904">

* As a stretch goal if you finish early, try the last exercise implementing a WebGL renderer.

### Section 4.9 - WASM Size (25 points)

* 10 points for committing code from Section 4.9 (shrinking wasm size)
  * and linking to your pull request in your dev diary

* 10 points for committing code that solves the first two exercises at end of Section 4.9 (shrinking wasm size)
  * and linking to your pull request in your dev diary

<img width="831" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/c0441fec-9ec5-4f49-8558-72efd9b393e7">

* 5 points for adding a screenshot to your dev diary of before and after optimizing your WASM size similar to the below
  * but taken from your development machine and reflecting code you have run

<img width="708" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/c18ed4be-00ee-4919-a29f-fff070407449">

<img width="733" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/3e8b947f-851d-425b-a0f5-75b7477916be">


Document any challenges or successes you experience as you complete the Rustwasm Game of Life above.