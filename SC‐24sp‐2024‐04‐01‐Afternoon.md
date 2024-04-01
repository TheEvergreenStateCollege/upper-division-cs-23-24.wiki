# Software Construction, Spring 2024
2024-04-01 Week 01 Afternoon

[Back to sc-24sp Home]()

## Software Setup

In this class, we'll give instructions on how to use GitPod workspaces
which will give you a reproducible development environment on school computers,
without administrator permissions.

You may use your own laptop if you bring it to lab,
where you can customize and install your favorite text editor, terminals,
integrated development environments, and more.

* [Create a GitPod account and workspace]()
  * If you don't already have one from a previous quarter
* Start up a new GitPod workspace from the `main` branch of `upper-division-cs`

## Git-Tac-Toe Email Exercise

In this exercise, imagine you are in the early 2000s and are playing a virtual version
of a board game by email.

https://web.archive.org/web/20001215015400/http://iecg.org/Algebra.htm

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/a98cf76c-2feb-48ac-9354-daf855a23f7c)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/3c2191f0-cdc6-493b-aef8-51720898998a)


* Form a programming pair and sit next to your assigned partner from the morning.
* Open up a browser tab to your Evergreen outlook email
  * https://outlook.office.com/mail/
* Copy the following empty grid and paste it into 

## Rustlings

We'll use the `rustup` / `rustc` / `cargo` toolchain to develop in the Rust programming
language in this class.

### In GitPod

These have already been installed in the class GitPod Dockerfile, and you can verify
that they work by typing the following into a GitPod workspace terminal.

The `cargo` command is Rust's package dependency and project management tool. It is similar to
`npm` for NodeJS, `pip` for Python, and similar tools.

```
cargo -v
```

The `rustup` command is Rust's tool version manager. It keeps `cargo`, `rustc`, and other tools
up-to-date. It is 
```
rustup -v
```