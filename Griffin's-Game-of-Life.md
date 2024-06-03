#  GOL

based on this tutorial:
https://rustwasm.github.io/docs/book/game-of-life/introduction.html

### Goals: 
* create conway's game of life using Rust, Javascript, and WebAssembly(Wasm)


##  Chapter 2. Why Rust and WebAssembly?

* Java’s garbage collection can make its performance bad/difficult to control. Whereas Rust has reliable performance. 
* Small .wasm sizes – Rust has small .wasm sizes because there is no extra bloat like a garbage collector.

What is WebAssembly? <br>

A simple machine model? And executable format. Designed to be portable, compact, and execute at or near native speeds

## Chapter 4. Tutorial

### Setup:
The Rust Toolchain: <br>
* **Wasm-pack**: https://rustwasm.github.io/wasm-pack/installer/
* **Cargo-generate**  – used to create new cargo projects based on a template <br>
Command to install: cargo install cargo-generate
* **Npm** – a package manager for JavaScript
Setup npm: https://docs.npmjs.com/getting-started <br>
or use command: npm install -g npm

### Hello, World!
When I run: npm run start<br>
I get this error: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/a114f7f9-db56-4126-9553-d75f2b4a652a)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/43f641c5-7d88-41e0-a28e-83617bed228a)

Now I want to edit the alert to say "Hello, Wizard!" <br>
To do this I've gotta add a parameter "name" to the Rust function greet in src/lib.rs, and I need to edit the greet output to print name. Then I need to pass "Wizard" as an argument in www/index.js.

