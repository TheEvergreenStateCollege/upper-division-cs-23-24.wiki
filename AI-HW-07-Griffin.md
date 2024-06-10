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

x is 
y is 