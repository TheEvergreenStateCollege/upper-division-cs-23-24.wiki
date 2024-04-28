![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/7bf99a46-01a2-44e6-9d36-f6cb7035866f) <br>
X makes the first move <br>

I created two separate code spaces to simulate two computers. Then O makes their first move: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/f3afbaa5-b10d-41e6-926f-19dda1702bba)

since I haven't pushed the changes, the code space for X doesn't automatically recieve the changes: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/b928d5ee-e33c-4600-b938-ef810e64f0f5)

So back in the O code space: I add the changes using git add, commit the changes using git commit, and push them using git push <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/206eaddb-fc34-4393-afa0-dc0e67761ec4)
--I forgot to push the changes, so it didn't work right away.

Back in the main repo the changes have been added: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/b44f0af4-6d71-4aeb-a45d-121cd27dcd2b)


now, back in the second other repo, I want to pull the changes: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0debd7ac-5027-493f-9964-f24e1137e2ff)

I continue this cycle till the game is complete... <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/00a1948c-00a6-4aa6-9e86-53ff6d9491ff)

Tie game.

Finally, I want to go back to replay the game from a different point. <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/a95da6e4-0a31-4b90-a65c-34a583a0130c)

Now I've checked out the commit, so I'm working on an older version. I'm going to create a new branch from this point: <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/63edb926-474b-4ffb-9745-b930aa7fe090)

When I go to push my new (redo) move I get this error: <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/3d2d9a53-9798-426e-859d-f633dd14fe4f)

Can I create separate branches on github? Or do I need to push this back to the original branch? <br>

Yes. I created a separate branch called redo using the command: git push --set-upstream origin redo <br>

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/34846038-15db-4d03-836d-7f84b154251a)

1. I don't believe there is a winning strategy to tic tac toe. The only ways I can see someone winning is if their opponent is bad, or if they convince their opponent to lose on purpose. <br>

I believe that the best move is to take the center square because it runs through all but 4 lines. I.e. you have more options and your opponent has less. However, even if you get the center square your opponent can prevent a win. <br>

2. I looked it up and apparently if you start in a corner AND your opponent doesn't go in the center, then you can win every time. This seems to have the same problem as the solution I proposed because you rely on your opponent not knowing they need to take the center square. This may increase the chance to win early, but after a game or two your opponent will see through it every time. <br>

pseudo code: <br>
if (first) { <br>
pick a random number 1-4. Each number is a signed a switch case assigned to a corner (optional) <br>
--alternatively you could always pick the same corner, or cycle through an array or list <br>

else { <br>
if (opponent takes corner) { <br>
   take center square <br>
} <br>


