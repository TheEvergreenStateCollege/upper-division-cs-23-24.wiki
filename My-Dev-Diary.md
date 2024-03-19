# Duc's Dev Diary

## Tuesday, March 12, 2024

I was working with Paul and we try to solve the sign in with bearer token. During the way, we did trials and errors and transitioning to WSL, on the way we encounter this error about the User.ts properties wasn't readable

```
TypeError: Cannot read properties of undefined (reading 'username')
    at /home/chikathetougemaster/upper-division-cs-2024/web-24wi/projects/Duck/dist/src/handlers/user.js:52:67
    at step (/home/chikathetougemaster/upper-division-cs-2024/web-24wi/projects/Duck/dist/src/handlers/user.js:33:23)
    at Object.next (/home/chikathetougemaster/upper-division-cs-2024/web-24wi/projects/Duck/dist/src/handlers/user.js:14:53)
    at /home/chikathetougemaster/upper-division-cs-2024/web-24wi/projects/Duck/dist/src/handlers/user.js:8:71
    at new Promise (<anonymous>)
    at __awaiter (/home/chikathetougemaster/upper-division-cs-2024/web-24wi/projects/Duck/dist/src/handlers/user.js:4:12)
    at findUser (/home/chikathetougemaster/upper-division-cs-2024/web-24wi/projects/Duck/dist/src/handlers/user.js:47:12)
    at /home/chikathetougemaster/upper-division-cs-2024/web-24wi/projects/Duck/dist/src/handlers/user.js:110:29
    at step (/home/chikathetougemaster/upper-division-cs-2024/web-24wi/projects/Duck/dist/src/handlers/user.js:33:23)
    at Object.next (/home/chikathetougemaster/upper-division-cs-2024/web-24wi/projects/Duck/dist/src/handlers/user.js:14:53)
```

It turns out I haven't save the file after this fix and also because I gave a null response to the function. here is what it is before

```
async function findUser(username: string) {
  const result = await prisma.user.findUnique({
    where: { username: request.body.username },
  });

  if (result === null) return undefined;

  return result;
};
```
and this is what I change after. 

```
async function findUser(username: string) {
  const result = await prisma.user.findUnique({
    where: { username },
  });

  if (result === null) return undefined;

  return result;
};
```
req is define on this line
https://github.com/TheEvergreenStateCollege/upper-division-cs/blob/main/web-24wi/projects/Duck/src/handlers/user.ts#L47

`request.body.username` is use for this line
https://github.com/TheEvergreenStateCollege/upper-division-cs/blob/main/web-24wi/projects/Duck/src/handlers/user.ts#L7

it doesn't work because the Express request wasn't inside the scope of the findUser function and request wasn't define anywhere on this file

I later encountered a problem during sign in, it seems that the signin-signup wasn't working. Therefore I asked Quinn for help and he pointed out that my if statement is compromised both as the sendFile and the if function, there's also an another problem I encounter later on using signing

After I resting for a while and come back, it gets a new error again. god forbid me to being successful in something 

it turns out I need to turn on the ssh command again

##########
Today I wake up and try to solve the problem that I got yesterday night about the conditions in this code execute the wrong way. For more information, when I run this code 

```
// Check if user exists and password matches
if (userData && userData.hasOwnProperty(loginEmail) && userData[loginEmail] === loginPassword) {
    alert("login successful")
    // Redirect or perform any other action after successful login
} else {
    alert("Inavlid login and password")
}
```

Turns out there's also an another listen that's currently active alongside with that. Paul shows me an another way to make it easier without stacking alert

This evening, Paul gathers us again for his office hour last check before Thursday main demo day. We help each other with our works, making each of me, Torsten and Riley server's running. We also doing the disaster server scenario again to let Riley share with Torsten's server after he can't log in, from there, we both set our separate server inside the Nginx and makes our server running

Late night commit

Today's presentation date

```
chikathetougemaster@LAPTOP-8U2KT215:~/upper-division-cs-2024/web-24wi/assignments/AkinaSS/Intro to web/web-hosting$ git merge origin/branch
Merge made by the 'ort' strategy.
chikathetougemaster@LAPTOP-8U2KT215:~/upper-division-cs-2024/web-24wi/assignments/AkinaSS/Intro to web/web-hosting$ git push
fatal: The current branch branch has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin branch

chikathetougemaster@LAPTOP-8U2KT215:~/upper-division-cs-2024/web-24wi/assignments/AkinaSS/Intro to web/web-hosting$ git push --set-upstream origin branch
Enumerating objects: 130, done.
Counting objects: 100% (118/118), done.
Delta compression using up to 8 threads
Compressing objects: 100% (95/95), done.
Writing objects: 100% (98/98), 2.16 MiB | 925.00 KiB/s, done.
Total 98 (delta 17), reused 6 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (17/17), completed with 7 local objects.
To https://github.com/TheEvergreenStateCollege/upper-division-cs.git
   986d73cc..07a59457  branch -> branch
Branch 'branch' set up to track remote branch 'branch' from 'origin'.
```
how you can commit things in without stuck in the main branch