hw 07

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/d76fa6f1-038f-4be4-82bd-30ec6a9d06ee)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/f3fcebf8-8c0d-40cf-b089-77a3f375efe7)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/75b81798-f6f6-4467-955f-3e66139280d9)

the self attention mechanism computes weights for each to weigh the importance of each token embedding in a sequence.

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/11a7ba39-8f96-4c9d-91f5-46fa7ad1c09c)

The goal of attention mechanism is to compute a **context vector**. <br>
Q. Is a context vector computed for each token? <br>
A. yes: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/78f95133-3857-4ab7-a078-58b81f0983f0)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/54b69889-be25-4867-9092-edea33a7c4d2)<br>
in the above example, each token embedding has 3 dimensions. A weight is calculated for each embedding using an embedded query token, which is one of the input embeddings.<br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/13e7c0ad-545e-40d9-b625-2220ee72949f)<br>
how I understand this is that a query embedding is chosen (each will have their turn), and weights are calculated using dot product for each input embedding. For example, weight from x2, for input 1 = (0.5 * 0.4) + (0.8 * 0.1) + (0.6 * 0.8)

So here we are creating attention weights. These weights are used to create a context vector for a specific embedding (look at example below). <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/8cce9556-251c-4815-9512-be5433d8bc15) <br>
Q. so does the context vector z2, replace x2 as the input embedding? <br>

Here is my simplified self attention mechanism: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/e166c18a-ce4e-4568-839c-d93a9805f818) <br>

After normalizing the output this is what I get: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/bbb99638-28ab-4ded-8e02-11ce4de853cb) <br>
Q. Why does one element have a 1 and all of the other elements have a zero?<br>
A.


Question 0: <br>
it is the process of translating abstract ideas into concrete data. For example, you could store data about the time of day you play a song, or the type of weather when you play a song.

Question 1: <br>

each day someone wears a different color shirt, depending on the day of the week <br>
x is a day of the week <br>
y is the color of shirt they wear <br>

Question 2: <br>
batch is the number of input samples (iii)<br> 
max length is the number of tokens per sample (ii)<br>
and stride is the number of tokens that are stepped over from one sample to the next. For example, one sample starts at index 0 and the stride is 5, so the second sample starts at index 5 (i)<br>

Question 3: <br>
[7, 128]

Question 4: <br>

Question 5: <br>
A. 3 <br>
B. ii

### Human Writing:
Article 1 (thoughts on perma computing): 
what is perma computing? <br>
permaculture focuses on sustainable resources? so perma computing focuses on the energy usage of computers.
I think this article can be summed up by the quote: "Instead of planned obsolescence, there should be planned longevity." <br>
the article emphasizes the costs of producing computer parts, and how humans should strive to reduce waste, and instead, increase the longevity of our devices.

the first part of the article talks about computer waste, how to reduce/reuse computer parts, and it lays out a blueprint for creating hardware with longevity and reusability in mind.

the second part is about co operation. It brings up two philosophies: yin and yang hacking. Yang focuses on increasing power in every way, forcing an environment into a clean and controlled space (think a corn field with rows of corn). Whereas Yin is about adapting to the machine/environment. Yin tries to find the essence of a computer to understand what it is good at. I like to think of the ugly duckling as an example, but instead, replace the duckling with a robot that doesn't know it's function yet. So the robot goes on a journey to find its function.

The third part shows that sometimes just going forward is not the only way to progress, but instead there are opportunities in every direction/front

There is a part about artificial intelligence. It talks about how we shouldn't be competing with A.I, but instead recognize that we have different minds/capabilities

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/3de6c893-ed88-4ee6-84a0-0d474f9e8956)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/53f4432d-f02c-46cb-b946-66590d316341)

when windows 11 came out a ton of processors went down in price because they don't have a chip built in to them that is required for windows 11. This chip is a cache for security purposes. Although these chips lack some of the security features, they've been used for a long time and still have plenty of good uses.

I love this article. There is a beauty to junk. Junkyards are filled with potential. I have a raspberry pi specifically for playing retro games. A lot of my friends have build computers for playing games in 4k, which is awesome, but it feels overkill for anything else. Also I feel like because Iphones have so many functions, it's hard to focus when I pick up my phone. It has so many functions that I forget half of them and/or become unfocused to the point it slows me down.


Article 2:<br>
this article talks about the incoming energy apocalypse caused by AI's power and water consumption. 

The first part is a warning that AI is using too much power, and the second part offers solutions: nuclear fusion, improving efficiency, creating limits on energy consumption

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/8c05e033-0187-49e7-8c6f-ecd227f5a685)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0339e2b1-292e-4ff8-9b77-5cd07d3e07f9)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0d6bf18c-7e19-436d-bb85-9d21141674a9)

both articles consider the forward progress of AI to be problematic. The first article focuses on computers and reducing our waste/increasing longevity. Whereas the second article focuses on AI. The second article does talk about reducing waste, but it also offers more solutions, specific to the AI problem.

This second article scares me. Humans are already facing energy and water problems. We need to consider how worthwhile those AI generated photos are because they cost a lot.
