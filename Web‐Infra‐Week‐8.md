# Web Infra Setup - Week 8
(Credits to Scott Moss and his Frontend Masters Course v4, NodeJS API Design).

[Back to Web Engineering '24 Winter]()

To fully-understand and pass a code interview based on this material, it is not enough
to type in the code below. You will need to watch the videos linked to in the homeworks above,
in addition to typing it out.

This material was first mentioned in
* [Web Infra HW 03](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Infra-Homework-03)
  * [Section 3: Object Relational Mapping with Prisma](https://frontendmasters.com/courses/api-design-nodejs-v4/object-relational-mapper-orm/)
  * [Section 4: Routes and Middleware](https://frontendmasters.com/courses/api-design-nodejs-v4/defining-routes/)
* [Web Infra HW 06](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Infra-Homework-06)

We began this setup for an Express API server in Week 3 in plain javascript.

This time, we are going through it again from scratch in Typescript.
There are only a few minor changes, and the end result is nearly identical.
If you already have a final project directory, you should add/commit any work in it first.

You can create a new `week8` directory in your assignments and create this new Typescript Express server with authentication functionality, then copy it over to your final project directory when you are ready, and knowing that you can always `git restore` any files if you need to go back to an earlier version.

The difference is that Typescript provides optional typechecking and better linting
in VSCode, features like auto-complete, auto-suggest, syntax checking, and more,
to catch errors before you even run the code.

Typescript compiles down to Javascript with the `tsc` global package (Typescript Compiler)
and also automatically compiles and runs it with the `ts-node` global package (Typescript version of NodeJS).

## `pnpm` setup

We use the Parallel version of the Node Package Manager (`pnpm`) because it saves space across multiple NodeJS projects,
such as happens in our class monorepo which contains projects from all our classmates.

To use it, we first install it globally, so that all projects can use it on a system, with the normal `npm`.

```
npm i -g pnpm
```

Now when you install global binaries with `pnpm`, it will put them in the following path, which you can check by typing

```
pnpm bin
```

You can add this to your command-line `PATH` environment variable by sourcing the initialization file for your shell,
usually 

```
source ~/.bashrc
```

Or closing your shell and re-opening it again.

You can also manually or temporarily add the `pnpm` binaries to your `PATH` with the following command

```
export PATH=${PATH}:$(pnpm bin)
```

## `package.json`

All NodeJS packages, even Typescript ones, are described in a `package.json` file in the root directory
of the project. You can tell it's a Typescript project because of the presence of
`tsc`, `ts-node`, and other Typescript related `devDependencies`.

We know they are *development dependencies* because all typechecking from Typescript happens at
compile-time (development time, on your laptop). It then produces just plain Vanilla Javascript (optimized and minified),
which then get run and served to your users (production or deploy time, on your AWS server).

As a general goal, we are a little more tolerant of `devDependencies` that help us do our job as
engineers faster, but we want as few deploy-time `dependencies` because they slow down our app,
take up space in our `node_modules` directory, and introduce complexity and possible security vulnerabilities.

To create an initial package file, make a directory and run 

```
pnpm init
```

When you open `package.json` you will see some version of the screenshot below.

<img width="482" alt="image" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/148553/2c2c2a90-826d-4ea5-aad1-dfe406411023">

You will need to add all the dependencies as follows.

### Dependencies

To add a run-time / deploy-time dependency called `some-package1` you would run

```
pnpm i some-package1
```

and you can install all of them at once with a space-separated list

```
pnpm i some-package1 some-package-2 ...
```

You would then see it appear in the `dependencies` key in `package.json`.
You'll also see it, and all its sub-dependencies, with specific version numbers, appear in `pnpm-lock.yaml`
`package-lock.json` serves the same function for the original `npm`, and you don't need both of the lock files.
You can delete whichever one belongs to the package manager that you decide not to use, and there is no harm in
keeping both files around for now.

### Dev Dependencies

To add a compile-time / development-time dependencies called `another-package1`, `another-package2` and so forth, you would run

```
pnpm i -D another-package1 another-package2 ...
```

You would then see it appear in the `devDependencies` key in `package.json`.
See the note above about lock files.