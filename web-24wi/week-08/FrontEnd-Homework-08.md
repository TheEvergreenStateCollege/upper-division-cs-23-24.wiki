# Web Front-End Homework 08
## Software Setup

If needed:
Continue working on getting access to FrontEndMasters via the GitHub Student Developer Pack, or setting up GitHub Codespaces / your personal laptop development environment.
  
[Web Engineering Setup](https://github.com/TheEvergreenStateCollege/upper-division-cs/blob/main/web-24wi/Setup.md)

## How To Apply Homeworks

Your goal for this homework is to reproduce the "Film Flowers" D3 graphics in the FrontEndMasters video, typing
character-for-character the examples into your assignment directory

```

```

then to adapt it to produce a data-driven graphic in your own project.

### Final Project
Starting with this homework, you'll create a project directory with your team and start applying this assignment to it. Follow the commands below in your laptop/GitPod/GitHub Codespaces 

```
cd <REPO_DIR>/web-24wi/projects
mkdir <YOUR_PROJECT_NAME>
cd <YOUR_PROJECT_NAME>
```

In this case, you will be adding data-driven graphics with D3.js from JSON retrieved from an API server.
If you are in Web Front-End only, ask your Web Infra teammate to create an API offering the following.

From [FrontEnd Homework 06]()

* /auth/register
* /auth/login
* /auth/profile

At this point in your project, you should have at least three page types.


Don't worry if those are the only pages in your final project so far: it is a good start, and you will add other page types in the weeks ahead.


[Final Project Details (work-in-progress)](../../FinalProject)



### Lap 1: Plain HTML / CSS / JS

Our goal in this assignment is to combine our existing knowledge from previous homeworks of
* HTML
* CSS
* JS
* the browser's `fetch` functionality
* an HTTP POST request to a backend API server
and we will now add to it a web `<form>` that lets us register a username and password with our backend server, which will let us login to *authenticate* ourself and *authorize* reading private data.

#### Readings and Watchings

Watch the following sections from the ["Web Authentication APIs video course ](https://frontendmasters.com/courses/web-auth-apis/)

* [Section 1: Introduction](https://frontendmasters.com/courses/web-auth-apis/introduction/)
* [Section 2: Web Authentication Strategies](https://frontendmasters.com/courses/web-auth-apis/http-auth-password-security/) 
* [Section 3: Classic Login Flow](https://frontendmasters.com/courses/web-auth-apis/enhancing-login-forms/)

You may refer to the [course notes website](https://firtman.github.io/authentication/lessons/classic-login/form-accessibility), however, we ask that keep it (or the video when you pause it) side-by-side with your text editor for typing, and that you do not copy and paste, as explained above.

#### Coding

We recommend that you do this and all work on your local laptop, GitPod, or GitHub Codespaces (your *development* machine).
We suggest that you do not work on your AWS server (your *production* machine, which is where we deploy our code)
for a number of reasons:

* You can use VSCode with its productivity features on your local dev environment
* these free tier `t2.micro` AWS machines are not powerful enough to support VSCode remote server well without crashing
* developing on your AWS machine represents another Git repo to keep in sync, in addition to its `.gitconfig` settings
* if you share the machine with your team or host multiple services, you would have to share the `ubuntu` user or create additional accounts

Everyone's workflow is different, and we invite you to find one that works for you and your teammates.

Before you start working, make sure you are on `main` branch and you start from a clean working repository.

```
$ git status                                                                     On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Follow the [git-branch-pull-request workflow](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/GitWorkflow) that we have been learning in class to submit your work.