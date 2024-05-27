# Processing Text for LLM:

## Setup

Class notes: <br>
https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/AI%E2%80%9024sp%E2%80%902024%E2%80%9005%E2%80%9002%E2%80%90Afternoon

Link to code: <br>
https://github.com/rasbt/LLMs-from-scratch/blob/main/ch02/01_main-chapter-code/ch02.ipynb

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/5e54715b-dcf5-47fe-b18b-b48640226c96)

## Tokenizing Text
--splitting data into smaller parts. I.e. dividing a sentence into the separate words. <br>

Output 1: Count Characters <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/5bd8e2b6-8a6c-4d5a-938d-d11d35709ccb) <br>

Output 2: Split by Whitespace <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/1422c6ef-e883-4bfe-82be-a43210f08f77)

Output 3: Converting Tokens into token IDs <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/d1c640f2-2a61-4345-8b74-f7a65ebfff6f)

Output 4: Encode a sentence from the dataset. Tokens -> token ID <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/0083209b-a144-4d12-918a-4fa5aef48554) <br>
-prints the Token IDs

Output 5: Decode the encoded text <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/ca3f473a-7116-4766-82f3-eae6db3f1b7f)

Output 6: <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/3e877b18-30bd-4f64-9c3b-5efc4b57eab7)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/51071b34-f671-4027-947a-389a4b40dbe3)

I get a KeyError because the word 'delete' is not a key in the vocabulary. 

Output 7: add meta-tokens <br> 
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/350fbbc3-a13f-4ca2-8ca4-cef9472acc21) <br>
-<|endoftext|> is a token that marks the start of a new text <br>
-<|unk|> marks unknown words <br>

Output 8: encoding a sentence with known and unknown tokens <br>
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/ff8027a4-6623-43e8-a8dc-ae47d392eb4f)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/114694086/8ddaccc8-ee56-4455-bc46-758088bcff93)
