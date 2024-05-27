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

