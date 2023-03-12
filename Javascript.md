May contain technical details.
This code is shared between encode.html and decode.html!

# JS Code
<img width="719" alt="image" src="https://user-images.githubusercontent.com/93639973/224533368-c0539085-0f8b-4ae0-8f90-40d39f098498.png">

# Variables
You're probably thinking one of two things:
1. What are those random letters for?
2. That's pretty insecure.

If you thought 1, then just wait, I'll explain soon.
If you thought 2, then you're right! This is why you shouldn't rely on it for important things!


***
The first two variables, `nonjumbledstring` and `jumbledstring` are both what they say they are. Strings! The first string is just the alphabet, the alphabet capitalized and then numbers. The second string is the first string, but jumbled up. These are very important for later.

***
The next two variables, `nonjumbled` and `jumbled`, are their counter-parts, but in the form of an array. The .split() method turns our strings into arrays.
***

# encode()

encode() takes in a parameter called "input". This is what gets submitted when you press "Encode!" on encode.html. It works in 4 steps:
1. Sets the output variable to an empty string.
2. Runs a for loop, that loops however many letters long the input is. (e.g "hello" would be 5, and so would loop 5 times.)
3. Figures out the index of the current letter in `nonjumbled`, and then checks what letter it would get if it used that index on `jumbled`. It then appends that letter to `output`.
4. Once the loop is done, set the HTML element with an id of `Output` to the output.

***

# decode()

The decode() is the same as encode() but reversed. It finds the index of the letter in `jumbled` and then compares it with `nonjumbled`.