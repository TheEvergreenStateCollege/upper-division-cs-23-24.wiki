# Software Construction, Spring 2024
2024-04-01 - Week 01 - Morning

## Welcome

What is software construction?

<a href="#footnote-01">
  <img width="200" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/cb214604-e8b8-4fb7-8144-ecfd5f221275"/>
</a>

Software construction is the central part of software engineering that deals with coding and debugging *large* programs in a *structured* way.

*Large* means from a few thousand to hundreds of thousands or million lines of code.
In this class, you will probably be writing or changing up to one thousand lines of code individually, and contributing to the One Class Project which may be tens of thousands of lines of code.

*Structured* means the code will follow a specification, either formal or informal, communicated and agreed upon by multiple people
(your teammates and classmates), and used to define and enforce the *interfaces* between different parts of our code.
But there we go italicizing yet another term that we have to define!




We will be introducing a lot of terms in this class, some that have everyday meanings, but we will use them in
a very specific way that practitioners and software craftspeople use in the industry to build effective, robust,
and flexible code, from small prototypes up to the truly monumental pieces of software that power our world.

<a href="#footnote-03">
  <img width="200" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/4d3ab308-379d-47cf-9646-9757883e3f6c" />
</a>

<a href="#footnote-04">
  <img width="200" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/1480f5b0-b568-4999-b42a-265163efae9f" />
</a>


It may seem like a hazy cloud of words at first, or learning a foreign language.

Similarly, when you first walk into a woodworking shop or makerspace, you may see a lot of unfamiliar tools and not know what they are for,
or even what to call them to ask a question. This is a normal experience, and when taken one-at-a-time, we'll learn
and build confidence as we work our way through the "shop" of software construction.
 
Over time, we'll make the meanings of these words precise as we practice using the tools themselves.
You'll be given lots of examples and practice in both constructing software and 
communicating with your fellow engineers-in-training.

<a href="#footnote-02">
  <img width="200" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/e8c3e7da-b44d-4d2f-8aca-a37ebe7184ca" />
</a>

The surrounding competencies, practices, and sub-disciplines that surround software construction to make up *software engineering* include
* **requirements engineering**: how to communicate with your community to know what to build
* **design**: how to make a plan and divide up your project into smaller parts, and possibly sub-parts and sub-sub-parts s needed
* **specification**: how to make precise what it means for your project to achieve its goals
* **refactoring**: how to refine, enhance, shorten, simplify, or otherwise improve your code while maintaining existing functionality
* **testing**: how to verify that your project meets your specifications and doesn't regress while refactoring
* **maintenance**: tracking bugs or ways your project can improve, monitoring its performance, and its lifetime after being released
  * this is an important topic, but we will not cover it in this course.

### Subtracks

Over the course of the 10 weeks of this class, in this track we'll practice three sub-tracks.
* `git` version control
* programming in Rust with the `rustlings` exercise

#### Thinking Phase
In the mornings we'll introduce, discuss as a class, and take notes *away from a computer* to think about all three.
You are asked to take notes in a notebook with pen, or a tablet is next best with a stylus or your finger.
A notebook is recommended so that you don't have loose sheets of paper scattered in multiple locations that are hard to find.
The Evergreen Bookstore sells a nice selection; nothing fancy is required.

The act of writing slows down your focus and helps you absorb material as it moves from your eyes, through your brain,
and to your fingertips.

#### Applying Phase

In the afternoon, in lab we'll apply what we've thought about and do hands-on practice in the lab. From there, you'll read
your notes and again the material will move from your eyes, through your brain where you'll recall what we talked about this morning,
and again to your fingertips as you type this material on a computer.

#### The Roadmap Ahead


Both phases are necessary and important. Without the thinking phase, we tend to get caught in a "guess-and-check"
mode of working which is very short-term and reactive. Without the typing 

|       | Week 01      | Week 02 | Week 03 | Week 04 | Week 05 | Week 06 | Week 07 | Week 08 | Week 09 | Week 10 |
|-------|--------------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
|git      | git          |            |         |         |         |         |         |         |         |         |
|rustlings |     |            |                |         |         |         |         |         |         |         |
|-------|--------------|------------|----------------|--------------|---------|---------|---------|---------|---------|---------|
|Project| tic-tac-toe  |            |                | game-of-life |         |         | universe-of-life |         |         |         |
|       | requirements | design     | implementation | requirements |         |         |         |         |         |         |
|       | abstraction  | interfaces | testing        | design

## Git Tac Toe

One of the first tools we'll use is a *version control system* called Git, a tool that was written expressly for
helping thousands of people around the world co-develop one of the largest and most stable software projects around:
the Linux operating system. [You can read more about the history of Git and Linux here](https://community.appsmith.com/content/blog/evolution-git-dive-tech-history).

Some of you may have used Git before, perhaps in the Fall and Winter quarter of Upper Division CS.
This quarter, we will focus on understanding the concepts and the underlying operation of Git via its *graph representation of commits*.

To do this, we are going to play the game of tic-tac-toe, which many people used to first learn to play on paper with pen/pencil.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/67338434-257b-4e93-8bb8-e0b92dcec503)

### In-Class Activity

We'll pause here. Pair up with the person next to you, draw a grid that looks like the hash sign `#` with enough space to write `X`
and `O`, and take turns drawing your symbols.

[Here are rules how to play.](https://en.wikipedia.org/wiki/Tic-tac-toe)

To play with another person, you may have questions how to proceed. What are some questions you have, or vagueness in the rules?
Collect three with your partner.

Questions
1.
2.
3.

Now, think back on your game and how you would define this problem more precisely so that you could write a program to play
the game automatically (a `TicTacToeSolver`).

Over the next week, we'll use this problem to practice both
* version control skills with `git`
* software construction skills to define and write a solver

We'll call it **Git-Tac-Toe** (groans are appropriate here) and play it on an ASCII grid that can be stored in plaintext like this.

```
|_|_|_|1
|_|_|_|2
|_|_|_|3
 1 2 3
```


[Graphs in Game Theory](https://medium.com/@jshreyas12/graphs-in-game-theory-8c6c09fa5d45)

## Credits

1. <a name="footnote-01">From https://www.planradar.com/gb/software-for-construction/</a>
1. Created with https://wordart.com
1. [Etsy's Engineering Blog: Code As Craft](https://www.etsy.com/codeascraft/why-we-relaunched-code-as-craft)