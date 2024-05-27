I was attempting to continue rustlings on my PC instead of my laptop and decided to try to use the nix flake instead. However, it doesn't seem to be working. Giving this error if you do nix develop
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/583e2b36-adb6-477a-92ce-2a75cb72d58c)

and this if you use nix-shell

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/b8e19d84-d965-4244-98fd-57984bbc2769)

Now is this me using it wrong or is this the flake file being done wrong. I do not know yet. But, as I want to explore nix and have done some already this seemed like a good time to start documenting that process. 

rustlings says this for context
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/af011848-60e4-454d-93ac-f9726e0cd851)

So we can clearly see that something has changed sense then. I assume, by these error message (more or less) matching that rustlings updated and the flake file wasnt changed. So, lets see if we can look at the flake file to see what we can do. 