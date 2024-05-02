# Riley Dev Diary
### 12 March 2024 - Tuesday
I followed along with the instructions to create a "profile.html". I am having issues on conceptualizing how to implement this in React instead of HTML, and also how to implement it into my specific project.
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/115034721/02301dab-df4c-4f93-91e3-b6f0ec7e36f5)

### Response from ppham

Thanks for documenting Riley. One way to use React's ability to combine JSX (a functional, Javascript-like subset) with
collections of data is to iterate over a collection such as this code which creates an HTML image for each item in a list.

https://github.com/TheEvergreenStateCollege/upper-division-cs/blob/main/web-24wi/assignments/ddnsc/frontend/week03/AdoptMe/src/Carousel.jsx#L28

## AI Self Hosting
### 25 April 2024 - Thursday
So I followed most of the instructions with some shortcuts that I found were easier. I recorded 5 minutes of a food review from Reviewbrah (Report of the Week). I installed TTS while I was recording the 5 minutes of the video. I just used a free converter online to convert the .webm to a .ogg. I then just dragged the .ogg into my codespace and ran it through sox to get rid of the silent portions. I ran the TTS with the converted .wav and was able to get decently convincing voice synthesis. I used his intro in the first test, and one of his iconic sayings "My disappointment is immeasurable... and my day is ruined". I didn't realize how much he emphasizes certain words in his intro, which I attempted to recreate with the text, but didn't end up nailing it. Also, he was outside for the review, which added a lot of background noise to the recording. Next time I will use a review that is filmed inside to minimize that.
![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/115034721/1f4fa7b2-8be4-4fff-aec9-48c6a1606c7b)

![image](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/115034721/23ee53ec-3893-4df2-a482-cbaf90d51cc4)
### Questions:

**Has listening to your chosen voice produced an emotional reaction for you? Say as much as you're comfortable.**
    Not really, I imagine it would be more emotional had I done my own voice/someone I know.
**Has it changed your ethical considerations that you wrote about at the beginning of the lab?**
    I already had reservations about how ethical voice synthesis was, and this kind of reinforced my feeling that it can be really dangerous depending on who's voice you are synthesizing.
**What would you better like to understand about the voice cloning process?**
How deep the neural network goes, how the audio files compare to the handwriting png's

### 5 May 2024 - Thursday
```
{
# 2.2

with open("../data/betty-crocker.txt", "r", encoding="utf-8") as f:
    raw_text = f.read()
    
print("Total number of character:", len(raw_text))
print(raw_text[:99])
# Output 1:
# Total number of character: 120284
# The Project Gutenberg eBook of Betty Crocker picture cooky book
    
# This ebook is for the use of 

preprocessed = re.split(r'([,.?_!"()\']|--|\s)', raw_text)
preprocessed = [item.strip() for item in preprocessed if item.strip()]
print(preprocessed[:30])

# Output 2:
# ['\ufeffThe', 'Project', 'Gutenberg', 'eBook', 'of', 'Betty', 'Crocker', 'picture', 'cooky', 'book', 'This', 'ebook', 'is', 'for', 'the', 'use', 'of', 'anyone', 'anywhere', 'in', 'the', 'United', 'States', 'and', 'most', 'other', 'parts', 'of', 'the', 'world']

# 2.3
all_words = sorted(list(set(preprocessed)))
vocab = {token:integer for integer,token in enumerate(all_words)}
for i, item in enumerate(vocab.items()):
    print(item)
    if i >= 50:
        break

# Output 3
# ('!', 0)
# ('"', 1)
# ('#72443]', 2)
# ('$1', 3)
# ('$5', 4)
# ('(', 5)
# (')', 6)
# ('***', 7)
# ('*2', 8)
# ('*4', 9)
# ('*In', 10)
# ('*Or', 11)
# ('*⅓', 12)
# (',', 13)
# ('-', 14)
# ('--', 15)
# ('.', 16)
# ('000', 17)
# ('1', 18)
# ('1-cup', 19)
# ('10', 20)
# ('11', 21)
# ('12', 22)
# ('128', 23)
# ('12″', 24)
# ('13', 25)
# ('14', 26)
# ('14-15', 27)
# ('15', 28)
# ('15-oz', 29)
# ('1500', 30)
# ('16', 31)
# ('16-21', 32)
# ('17', 33)
# ('175', 34)
# ('18', 35)
# ('19', 36)
# ('1939', 37)
# ('1948', 38)
# ('1¼', 39)
# ('1¼″', 40)
# ('1½', 41)
# ('1½″', 42)
# ('1¾', 43)
# ('1″', 44)
# ('1⅓', 45)
# ('1⅔', 46)
# ('1⅛', 47)
# ('1⅜', 48)
# ('2', 49)
# ('20', 50)


# Output 4
# [1, 58, 2, 872, 1013, 615, 541, 763, 5, 1155, 608, 5, 1, 69, 7, 39, 873, 1136, 773, 812, 7]

# Output 5
# '" It\' s the last he painted, you know," Mrs. Gisburn said with pardonable pride.'

# Output 6
# Traceback (most recent call last):
#   File "/workspaces/upper-division-cs/ai-24sp/assignments/rilesbe/week5/tokenizer.py", line 135, in <module>
#     tokenizer.encode(text)
#   File "/workspaces/upper-division-cs/ai-24sp/assignments/rilesbe/week5/tokenizer.py", line 14, in encode
#    ids = [self.str_to_int[s] for s in preprocessed]
# File "/workspaces/upper-division-cs/ai-24sp/assignments/rilesbe/week5/tokenizer.py", line 14, in <listcomp>
#  ids = [self.str_to_int[s] for s in preprocessed]
# KeyError: 'Hello'

preprocessed = re.split(r'([,.?_!"()\']|--|\s)', raw_text)
preprocessed = [item.strip() for item in preprocessed if item.strip()]

all_tokens = sorted(list(set(preprocessed)))
all_tokens.extend(["<|endoftext|>", "<|unk|>"])

vocab = {token:integer for integer,token in enumerate(all_tokens)}

for i, item in enumerate(list(vocab.items())[-5:]):
    print(item)

# Output 7
# ('\ufeffThe', 3375)
# ('<|endoftext|>', 3376)
# ('<|unk|>', 3377)

tokenizer = SimpleTokenizerV2(vocab)

text1 = "Hello, do you like tea?"
text2 = "In the sunlit terraces of the palace."

text = " <|endoftext|> ".join((text1, text2))

print(text)

tokenizer.encode(text)
tokenizer.decode(tokenizer.encode(text))

# Output 8
# Hello, do you like tea? <|endoftext|> In the sunlit terraces of the palace.
}
```
