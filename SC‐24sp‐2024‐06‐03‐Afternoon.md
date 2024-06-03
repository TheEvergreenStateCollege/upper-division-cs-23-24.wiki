# Software Construction, Spring 2024
Week 10 Afternoon

## Previous Homeworks

Remember to catch up on these previous homeworks that include Rust book quizzes,
Rustlings exercises, and Game of Life.

[SC Homework 09](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/SC%E2%80%90Homework%E2%80%9009#part-3-rustwasm-game-of-life-60-points)

## Multithreaded Game of Life

We will complete our [Rust + WebAssembly implementation of Conway's Game of Life](https://rustwasm.github.io/docs/book/game-of-life/introduction.html).

### Dev Diary

[Start a dev diary entry for today.](https://github.com/theEvergreenStateCollege/upper-division-cs/wiki#add-and-update-yours-here)


### Performance Measurement, Single-Threaded Baseline

You want to get a baseline for how well your single-threaded game of life is performing.

First, implement the Time profiling and optimization using
* your web browser's Performance tool in the web inspector
* `cargo bench`

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/f871ec6f-bc00-46fd-90d8-95ae83a22eff)

https://rustwasm.github.io/docs/book/game-of-life/time-profiling.html

Take screenshots of
* your Universe grid
* the performance waterfall diagram
* your `cargo bench` command-line results

And add them to your dev diary entry for this lab with your interpretation of them.

### Add Multi-threading

Using Rust's `thread::spawn`, atomic reference counter (`Arc`'s), and mutexes if necessary,
add multi-threaded support to your game of life and measure it's performance on a
grid of 2048 by 2048 cells, and as high as you can go before your `tick` animation frames take 500 milliseconds each.

Again, take screenshots for the 2048x2048 case and the 500 millisecond case, of
* your Universe grid
* the performance waterfall diagram
* your `cargo bench` command-line results

Add them to your dev diary entry for this lab with your interpretation of them.

#### Some Resources

[Rust Book Chapter on shared state concurrency](https://rust-book.cs.brown.edu/ch16-03-shared-state.html)

You are free to use any design and implement it as long as you use at least two spawned threads
and divide up rendering your Universe grid between them.

You may wish to focus on your `tick` method, and how to divide up the Universe grid among the threads.