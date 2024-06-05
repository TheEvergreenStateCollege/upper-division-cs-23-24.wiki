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

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/704f6486-d2e7-44fb-b764-760e73396c80)
again this is like.. how to define things. Not sure what else to say. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/ca9aede9-bad8-4c2e-abcc-2cd70862eddb)
dont copy when you dont need to but also it takes ownership because rust. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/db832f5a-5f8b-488b-b3f4-04e6ac244cb3)
syntax works idk what you want me to say. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/159fe68d-ea3e-42c8-94fc-1a818c8797bd)
x takes ownership. Yay..

## Rust Book Quizzes Ch 6
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/f64b6df7-5aab-4ed1-84fc-e4bbc2086bfc)
trying to put null. Nice try.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/d8cc843c-62b4-4274-b67b-1d52c6eaa4b5)
Not the point of option.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/5eb0ea7c-222f-4e9c-bbc3-72fd81f17b82)
I don't like the syntax but. This is similar to drop through in C and better..sorta? Would have overhead without compiler optimization stuff. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/91bf1547-24a0-4f7c-a3d2-514cf2e36573)
I guess that's one way of one lining it. Sure. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/9d269163-a4d6-47f0-ae73-807c9cf19587)
Ownership changed.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/77653ca1-0bc8-4d22-8c4d-198fc308081e)
Its pretty odd. but you could see how that's the same. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/3eb9044e-d0ce-4276-be53-bb745994686b)
I like match but if there is nothing to match against. Of course.. you want if. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/ca8e66df-e9ea-4ce0-b5c6-efc11624946d)
You say it rust book. you say it. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/e330a090-2918-42bb-9eac-e73e162dce81)
yea that would be bad. Darn borrow checker. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/575bad9b-4c25-4a7b-9be2-ad2862af7732)
Copy on write is great. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/624515f0-098c-4c5a-af92-23ac624aa00e)
I mean if you have the arguments at this point why not be able to change them. Tough.. if this was legit main, there's some fun problems there. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/3dbf947a-a070-4f47-b52e-ae93e601af13)
I sorta feel like unwrap should just be avoided as much as you can. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/828ac28e-dc5a-4136-9766-807897170f58)
Not really sure what you want me to say anymore. Match is good.

## Rust Book Quizzes Ch 7
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/51b05f67-21c1-412d-9ae6-9b8d886bd9ea)
Yep. that's what they are. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/372b22b5-1b1f-45e3-a3c5-10bf1b165d70)
Thought if it were C we could make .o files we can compile faster by organizing code in development. From what I can tell. rust needs to make multiple passes through code and I dont think the borrow checker can cross check somethings usability so I don't think we get that. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/56c4f1a7-0158-4e9f-8b72-31371a08cb99)
mmhm that's the keyword. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/47b85add-dede-4bfd-a011-d88141bcf723)
The compiler doesnt know about that. bar isnt public.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/6a9dcb62-4d68-494c-8bd8-ff43ff8d2e68)
A little convoluted but that's ok. Easy enough to follow. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/6748fde2-7d16-4de6-aec7-ba6f35fe7131)
why... *sigh* ok. Just because you can, doesn't mean you should. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/988005b0-ecc2-4477-b05b-d9714e43c727)
It doesn't compile because the data members are not public. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/34c82dc8-e019-4c50-9f18-a8911e0f6354)
that is the use keyword. 

and, man. don't do that. Why does it even allow that?

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/a8fc036b-b56b-454a-9927-79aedb3eacd2)
Well where else would it be?

## Rust Book Quizzes Ch 8
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/68f14342-2022-4c10-8239-ddb07dbc7f77)
Ownership! again! 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/f82e9969-6f1a-4498-83be-ab5ae8b8979a)
This one is a bit tricky but the important part from the one above is how its not weirdly recursive.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/d0b387d0-e84f-4dce-bdaf-5777c9e22541)
Its all bytes at the end of the day and &str cant be invalid. byte slice knows nothing.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/5669e515-f45f-45c9-99f2-7cfe1cd00428)
Ownership again! muhahaha. I think you need to drop them or something I am unsure. either way still a design issue. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/43c27e11-e3d5-4de4-94d7-1a3fb42779bb)
Im going to be honest, that one had me going for a bit. But mostly due to the de structuring.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/641ee50f-0ad7-48ab-a79f-603299b0714e)
remove requires mutable.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/205a9ffb-82c9-4acb-9939-07f36f5185e2)
cant have more then one mutable handle at a time. Something like that?

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/d145db5e-f90f-4605-ab44-d3170fabb779)
We don't want to make a new vector and we also need to be able to index properly.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/d0084d7e-7e82-4063-861b-fcb229ab714a)
cant mut barrow something more then once and the compiler doesn't look if something is the same element only if it could be. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/acefbfe3-23f3-4c58-b9a1-41133fb7bdd6)
Honestly just none of them looked right. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/7d32b0a8-bd3a-4394-a3ad-cbdc666f9a04)
This is actually kinda mind blowing. But it does make sense. But, I could just, know this. If it were C/C++. 

## Rust Book Quizzes Ch 9
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/5a960b0a-19c8-4b27-986a-e1d7523f0434)
Didn't know about that first one actually. Cool. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/273522be-0d36-4385-a6ee-800080c6b728)
Cant pass around pointers for return so we have option (or result)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/cbb9baf2-2924-4a18-b42d-11998d96676a)
you need to handle errs
option and err are not the same. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/1f13f4d3-fe8e-413d-aa36-d3ca57830e57)
we probably wanna at least try to recover.

## Rust Book Quizzes Ch 10
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/a490fa37-d31a-4e43-b83e-820dac42032c)
Ok ive done some reading and as far as I can tell.. I think it needs to be either usize or i32 or whatever the most general is. But I really don't know what it would be. and I cant find it mentioned in the article. So. Not sure. but thats the thing. I dont need to know. SO.. *shrug*

it asks for the value, the value is 3. nvm. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/022f286f-9822-4fde-a8bd-737c8d8d57ab)
we cant assume anything

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/5b7cbed1-f6d8-4b0e-9d79-353ef31210c1)
rust doesnt have function identity. I know. weird right?

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/770b8b95-60d3-4e74-9d56-283047572ca9)
you would think its bark(silence) but it sneaks a new line in there. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/0577ed66-a5d0-40e7-a4fc-0249212abb9f)
Imagine if you could just link any two things together in a stray file unrelated to these two things?
That's why we wouldn't do that.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/b5f1a787-8421-43c7-b9eb-3a9fa8046a1e)
Im pretty sure this is basically a function pointer. so that makes sense. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/1fe5c900-8477-4fb8-8992-23e859ba81d0)
it displays and it clones...

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/70d4ba58-8eb5-47d4-b26c-d17603048b2e)
thats what they are...
cant returrn something with different lifetimes

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/cad6ff62-8237-4de3-a79e-e859dceba9e4)
Long live static, long live the program!

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/8362a6aa-4b64-46ec-8841-8dd5504dd247)
needs to permiate the entire thing. How would it do it otherwise?

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/f1b25b98-b6dd-40c2-8a24-2fbf3d689b55)
Ah neat. doesn't know what do with the syntax.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/6f564f2f-4444-4d25-b4e7-88f78c3c2698)
I wonder if its things like this why const correctness is never done correctly in c/c++
Obviously you need to have a mutable ting to sort it.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/6d4f18db-c83d-4c29-9e3a-6c16f22ebf3b)
needs swap. cant edit in place.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/a1bcc277-576d-4998-baea-33998191776e)
not suppose to make a copy.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/f1326d94-c75f-42c4-b0ae-4866ba6427b8)
More ownership

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/a39647d1-594c-4df8-8b8c-98fe08081556)
That dang borrow checker making it so we cant have nice things.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/d56f1ee8-7d05-43f8-b99f-85ca0d64cfeb)
Were internal so we can look at it directly and not mess up ownership. 


## Rust Book Quizzes Ch 11

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/21c1f946-f5b1-4fb0-a1b7-89c209f57d84)
That's how it works. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/24b7a26a-c999-45a3-b4b9-4974ba42daba)
uuuuggggh. OK. fine. h is exclusive to the other test. though I cant say this is like that helpful. I don't feel like that should matter.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/1a44a9c5-1857-4f02-8bb0-2887a81df917)
I would like to mention how, this is exactly the kind of thing we should be thinking about when organizing tests. like, Rust supports those test directories. But internal functions are also probably worth testing and knowing the limits of. So. There are things to think about here. IT should test interfaces not the real meat of something. At least that's my takeaway. 

## Rust Book Quizzes Ch 12

No quizzes in this chapter.

## Rust Book Quizzes Ch 13

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/aab02906-9645-4a70-8a3d-1a60b36bc283)
This makes perfect sense really. In terms of interface it should be clear by looking at a function what it takes and what it returns. Python is very frustrating due to this. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/eb01de71-e1c2-4bae-ad2f-2cc48074c944)
S gets moved into actually nothing. Aptly named. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/5f144e0f-cf5e-4509-b3ad-c105e38e0175)
That borrow checker is out to get ya. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/8e905e67-8edb-4fa9-89c2-1f1f112a1d11)
The add is called after. Whats the point of that?

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/53861c63-750c-4975-af36-29fb4fd21948)
FnMut is more descriptive

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/5bb7ce13-b5bc-445b-9397-fcf15d6515f5)
Fn is the most acurate description still.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/6997c587-f304-4d2b-b32c-799368356ed1)
oh lovely...

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/72c5a1ba-4668-4fcd-876d-8850eaeeb818)
Like.. sure.. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/d7132853-8146-4855-83b1-f1d41a691f0a)
Itterators are like that. its nice. Check out how for_each() in cpp works. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/6a116e18-53ae-4283-94f4-79fcea6bb851)
This was hard to follow, and I don't think I can make a shorter answer then there answer. Don't write code like this. 

## Rust Book Quizzes Ch 14
We don't do this one,
## Rust Book Quizzes Ch 15
Or this one.
## Rust Book Quizzes Ch 16

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/aa1d6bef-4d0a-4c23-b7cd-43599d1a7f5a)
n gets copied and thus moves away. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/7442a96b-4d38-4acb-b601-e10f6210f372)
More borrow checker shenanigans for ownership and stuff. I think threads absolutely need there stuff in arc. I cant find a good way not to at this point. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/7a9073cc-ef7e-421c-a4d4-a585e0a834d1)
mpsc is a thing for sharing information between threads. its pretty cool. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/1bc7cc78-36db-4fae-9d49-3cc071b72ec1)
we don't mutate unless we tell it to explicitly.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/2bc33585-a6a8-4203-a13f-858dde3ba2dd)
mutex unlocks when it goes out of scope. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/3145db5d-1d54-4b53-aeb8-d0d8854f3062)
arc is only atomic for the counter. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/fb3ede46-ce5d-44ea-bc53-99a885f1ff06)
Send trait is the most valid. 

## Rust Book Quizzes Ch 17

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/64e14409-1016-4b93-9459-d570813e398b)
That's just how it works. But no inheritance.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/93033071-1445-47ed-af0b-6a8411a23b50)
No inheritance. but like, again. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/2dec3af7-a831-4aeb-b0d1-dd865f8287ea)
Don't do that.. why.. why would you do that? If your worried about compile time and binary size your using the wrong language. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/f8e1801b-56e0-4f75-99f7-07e36cdb228e)
What am I even doing anymore... Like. I think rust just wants to work simpler then this. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/069c8aa0-56cc-4402-9e6b-fb99c18c3879)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/6f78d211-3bad-4a86-aaf9-21dcd4bf3d5f)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/2ee5a3d5-93f5-4c97-b0c3-cd08c23f9628)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/9f0bacc4-38bb-4670-9ed6-9d765e25781d)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/d982b866-1722-44c3-80c8-0512d9c29335)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/9fdd3c27-1211-4d0a-b109-b166cc5fad83)
OK so these were failing to load properly so you just get them all in one chunk. 

Ok. heres the first question

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/932c54c1-1b43-4e83-864a-2c4617a2dfbd)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/026f42ba-a8cb-4f36-aeb9-22850ddc71bf)
cant be mut

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/f2fe8a38-65f0-4234-ad7c-78bbfce9e0a0)
we weither RC or clone / copy over and over again. 

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/55217680/05ed0f77-486e-4113-9770-b1798c00837b)
if RC then you lose control over its allocation completely.




