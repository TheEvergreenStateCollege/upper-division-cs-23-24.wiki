Ok. SO. I guess Ill list the quizzes here. 
# Quizzes
## Rust Book Quizzes Ch 1
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/07e786a6-6841-4488-ac3f-8e650512605b)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/b6b2480b-48fb-40e3-8f1a-ad43fbca96c2)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/413d9c0a-8465-4fc5-bfd1-db0e11a749ea)

Not really sure there is a lot to explain here.. Though, its strange cargo doesnt check for changes. That seems pretty basic. But I assume it means like. Never mind, I guess the wording is just a bit strange. It wont auto try to compile just from changes. That's fine. 

## Rust Book Quizzes Ch 2
No quizzes for 2.

## Rust Book Quizzes Ch 3
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/dfc334aa-20df-4f37-9f29-256010f45bed)
Pretty boilerplate. x isnt mutable, mut is the keyword.. yada yada..

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/19d3cabc-c572-4967-9ee5-c90e08616add)
For a moment I thought a constant value sense it evals it a compile time it wouldnt allow math but. eh. just means it can be in global scope. Whatevs. Thats Ok.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/cbc06b87-8e04-484e-bc6d-976ac8cd52ed)
Shadowing is weird. But it lets us do some neat things. In this case the shadow dies with the scope and it reverts. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/23016a8d-21f1-4129-a3b2-9f8d5d78d978)
fsize isn't a type. rip.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/2eed93a9-72aa-4569-a4bc-ab07a9de9813)
cant mix types because of memory. If you needed this you could make an array of an enum sense enums are part enum part union. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/919fe2f0-4134-4f1d-95eb-527ab7d83ad9)
These kinda feel a little too "well yea, thats how its defined" to speak too much about it. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/a34369b4-6021-445f-aebe-9419673a5c3b)
Not sure what to say. tbh..

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/7cc369ad-2914-440d-bd4a-092e34c1e60c)
I do kinda wish it did have 0 false all else true. But. whatever. That's ok. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/92721b80-d752-4d6e-9b18-61e20659c0c3)
*sigh* right. its saying 5 is the value, 10 of them. Right. Rust is weird.  

## Rust Book Quizzes Ch 4
Good to know if you take a look you can no longer submit something...
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/5ff37311-5da2-4093-b89b-b290337e3502)
You can *have* it. just don't *use* it.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/5dff8f02-6c89-48a4-b33e-0117e34aed17)
Append appends. I don't know what else to say. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/93e9e899-e48d-4495-9458-81810576eb44)
I mean, it explains it better then I can. Like, no sense in shortening that. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/718a4bf7-78c3-4511-abc5-417585637750)
I see now that I was just not understanding there question. The function doesn't do anything. therefor, who knows what happens to it. It takes ownership and then instantly poofs the data. It doesn't borrow. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/eaf66e46-e9b3-4036-89ce-4ca9afddd5f0)
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/c4cc3add-9806-4e2a-ab3d-006fa9696028)
This is like, why, we like references. This is kinda the whole point. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/59719024-2079-4b84-a25d-f4cd826c864a)
This t is in charge now, s cannot change. that makes sense. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/04c86b5c-733b-405b-8c9e-0127970773a9)
Borrowing is really just.. always finicky. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/e8b978b1-ddfb-459e-83bd-141281fc5a13)
I dislike the borrow checker. thought this is really a design issue of the program. Silly cases don't make a lot of sense. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/a5a2c47d-752e-4c2d-b5f9-b13e9ebdad09)
yea these don't compile because you guessed it.. the borrow checker. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/6db76ba2-eeaf-412d-8242-ed25ce5c14c7)
These ones are really difficult because, this is like, the design of rust. To avoid these. So its really hard to think of what the syntax would be doing. To much abstraction for my C brain. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/1124e6b8-35e8-4545-bdba-862767a98bb8)
So, you can't do that. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/45e9fbc2-2ace-451e-924d-3e5fa2a368b0)
clone is our friend. Just a shallow copy I believe. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/8db597cb-1668-45ef-915a-23838e7c948c)
it mutates the vector. So.. its needs to be mutable. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/e6083b0e-8449-4e89-9871-2b96bb33d92a)
No reason to have primitive types on the heap. like, you wouldn't maloc a int. Why bother? So rusts abstraction isn't going to either. 
All things die from scope, so when there's a copy it goes kaput.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/0d5f9a55-dc66-40af-b312-228ed4fc06ba)
Ok you got me that time. I just thought, it must be an index out of bounds. But the compiler doesnt do that. Which.. ok fine. Thought that was the point but ok. `The issue is that Rust doesn't know for sure that v[i] and v[i - 1] are referring to different elements.`  I.. I don't quite get that but uh. Sure. Ok. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/ea30d174-5cb4-458f-a790-4fda7cf67fee)
Honestly I felt like I understood ownership more before this. Name now owns the input and thus dies. Without the rust analyser I cannot code rust for exactly this kinda thing. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/f704b582-487b-4f12-951d-72e422f48011)
yea because string has overhead. &str is bare minimum. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/9f08afcd-35e7-456c-a6c7-1f6b075dfa83)
This has to do with knowledge of the function calls a little much for my taste. But that makes enough sense as its just a reinterpretation that needs a different interface.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/b4688570-9dd6-48dd-bf69-be5058000f55)
This makes sense. that was the only one that was mut and didnt return. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/80337830-dc23-4474-99d7-38b8d2182cfe)
doesnt show the whole thing `fn find_contains(haystack: &[String], needle: &str) -> Vec<&String>;`
reminds me how 'a' == 'a' is ok in c but "a" == "a" isn't. because the second one sees if the memory segment is the same. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/656f761c-1cc0-4884-9fbf-4bf98a07c283)
It obi needs unsafe code but this answer is more specific in why. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/f790aeef-0155-47d9-8323-4951344fc31c)
doesnt own because own lets you move. and.. well you can read the thing on screen. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/db982477-5715-41b6-a2f5-1aa7e1052640)
Just.. kinda the definition. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/6019fc80-eb0b-4177-8cc4-7818c4b9013b)
frees on this function and its return value. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/9fe1bd0c-c24d-4a7b-8897-8e49730c42e0)
I don't like the notion that this can happen. Like. It cant know. But, it should be ok. So if you warped this in unsafe it would be fine. 

## Rust Book Quizzes Ch 5
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/de9dd570-0625-4227-9f72-3dc2e287fa38)
Ok that tripped me up the ..a syntax but .. to a is just one so. thats fine. Should be a warning.. imo.. let me see.. Nope. not a warning. *sigh*

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/d26d78dd-8242-4532-b208-bada0e547989)
Different data members. Very glad this works this way. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/acbf5a38-638c-4d26-a3ca-9fce9577bb9a)
ownership! uuuuggggh ok. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/48a050ba-554c-4d63-b2b5-f70ea76ab9f8)
debug imo is also ya know. Faster to define. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/69a04591-cd2c-40f9-9635-668898ee6674)
p isnt a type. and new() is only a suggestion. neat. Of all things NOT to enforce though... why?


## Rust Book Quizzes Ch 6

## Rust Book Quizzes Ch 7

## Rust Book Quizzes Ch 8

## Rust Book Quizzes Ch 9

## Rust Book Quizzes Ch 10

## Rust Book Quizzes Ch 11

## Rust Book Quizzes Ch 12

## Rust Book Quizzes Ch 13

## Rust Book Quizzes Ch 14

## Rust Book Quizzes Ch 15





