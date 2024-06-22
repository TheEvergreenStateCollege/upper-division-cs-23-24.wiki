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

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/476363d6-e824-4b95-839e-6c31ef8cdd95)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/cea61fe7-27d1-4ca3-98c2-d996a96085d4)

I've done both of those things, but the alert output won't change: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/b8692a59-89ca-426b-b5d9-7a5b7aa74262)

-I accidentally put @ instead of & for the type of parameter. After fixing this it still doesn't change though. <br>
-also I didn't add in the &format! macro which inputs the variable into the string and returns a string? <br>
-finally, I missed this part: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/a058bfb2-f858-433e-9b52-b8185428ba1f)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/7f89db76-9d0c-45ea-827d-77b2a3c91559)

### Implementing Life
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/aa4ca903-75db-4263-bdf9-90eb8220f883)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/250fc183-2775-471a-938b-3c2fa0b8aceb) <br>
I don't fully understand this, but I'll leave it here to wrap my head around it.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6d200a06-baa8-417a-a019-977626b2c84a)

I'm still confused what usize is. It is returned by the get_index function. 
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/8aa59316-41b7-4f65-9d8b-277f7bb38a0c) <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/ff3b7dcb-06ab-4472-8940-f8eff3be6015)<br>
okay, so usize is unsigned and the size depends on if the architecture is 32 or 64 bits. <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/7a642005-cffd-4afd-bb6e-0ded35d1cf46) <br>
this matters because the different architectures have different sized memory addresses


After making the render loop this is what I get: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/27729d7e-7621-4a4f-878b-0022e1ddabc2)

### Rendering to Canvas Directly from Memory
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/eb2133b4-c5fe-4c89-af13-2424f509ca5a)

It should now be alive, but instead I have an empty grid: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6f5f29b5-eab0-4d82-9593-5122975a98cc)

I'm getting this warning from the server: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/c3670a7d-50f6-4ee6-b82c-ddffe12737d5)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/dff571ef-fb0c-4bb5-bc6d-18403a7014e4)<br>
I don't have a wasm_game_of_life_bg file<br>
-nvm, it is in the pkg folder?

I added .wasm to the end of the path and got this: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/1317e6b4-fc24-4298-ad08-cfca6c645813) <br>
-I didn't add /pkg/ into the path

but it still doesn't move..<br>

in the inspector I get this warning: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/f76ff2aa-9b24-4e09-ba4e-2c2928f060ac)

### Debugging:
after implementing a debugger I should be seeing console logs like this: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/881fac23-1363-4117-a8cc-ef73204f58d7)<br>
but instead I am seeing errors like this: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0889026e-6808-4c0e-bf76-f09da1f16605)<br>
I'm going to move on for the moment

### Play/Pause
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/587d8fe9-b799-4bb7-bf9d-98dace080613)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/78af212a-139e-44b6-8168-53c5e2065dde)


### Interactivity
Note: the play/pause button and fps counter are only visible in the inspect. They used to be visible otherwise, but something happened. I've tried troubleshooting it but it's taken a while and I need to move on. When the program is paused you can click on a cell to bring it to life.

when I go to build I get this error: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/3e8f64ff-06dc-4edc-b7f3-d75ac0a7535a)

for now I'm going to remove panic hook from the dependencies in cargo.toml <br>
I cut these lines: <br>
[features] <br>
default = ["console_error_panic_hook"]

I ran wasm-pack build successfully now, but when I load the page in my browser nothing is showing anymore and I get this error:<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/edabb69c-5d85-48d7-b06f-aeabf5d2a6aa) <br>
it looks like I misspelled event Listener in index.js

I fixed that, but now my pause button won't show/work and when I click around in browser it lags now. <br>
I walked away and had lunch, when I came back the button had returned and the interactivity works! Epic. I will fix the lag in the next section. --it's broken again :'(

### Time profiling
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/6b7ecb00-6fae-43df-a49a-77e4db7cfe6f)

now it shows the fps

I added in functionality for time profiling, but inspect is greyed out. I think it is because I'm on a library computer and dev tools are disabled by admin.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/27e94b0f-62ad-47b8-b917-5f683717ea48)
<br>
I got it to time the first tick. My browser is running super slow to the point I can barely open the inspect. It only times the first tick, but I'm not sure if this is because of how slow it is. It also pauses in debug mode?

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/89542af0-6b9c-4b61-a25a-4afedbba7dbf)
<br>

FPS counter:<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/cdc10fc0-a6ca-4e22-a043-9d0b50e52f28)

the timer only shows when I pause the program. It should be showing up every after every tick, but instead I see this:

<img width="499" alt="Screen Shot 2024-06-22 at 1 31 08 AM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/d75973d5-c111-4a7a-9dda-d1b17a859487">

### Shrinking .wasm Size
in cargo toml I added lto = true to profile.release. This is supposed to reduce the size of functions during compilation?

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/cba6420c-f51a-4245-b3ee-91a25c528e07)

in cargo.toml I changed opt level from "s" to "z" <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/e33b6455-2a96-46a6-8c49-bacbdade9939) <br>
after changing this setting, I tried to run wasm-opt -Oz but it says it is not found, so I used "sudo apt install wabt"
I also tried: cargo install wasm-bindgen-cli
and I tried adding $PATH:$HOME/.cargo/bin to my PATH, but still it says command not found.



