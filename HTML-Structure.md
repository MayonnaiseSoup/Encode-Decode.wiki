# HTML Structure
This page is designed to explain the way the webpage is structured, and may contain technical details.

# The Code (Encoder Webpage)
<img width="615" alt="image" src="https://user-images.githubusercontent.com/93639973/224529806-7eb5ddc5-0da1-4c17-a001-a33c184b85bb.png">

# Explanation (Encoder Webpage)

### `<head>` tag

The `<head>` tags contain information about how your browser should render the webpage.
It also contains links to external files required to run the website such as CSS files.
It contains the title of the website, which in our case is simply **Encoder**.

### `<body>` tag (the juicy part)

The `<body>` tag is where the parts of the website you can see are located. The first line in the body is the `<p>` tag, which contains the link to the decoder. The rest of the code is separated into 2 `<div>` tags called:
1. container
2. credits

Container, holds our `<h1>` tag, which is the big text saying "Encode", it contains our `<script>` tag, which links our HTML to the JavaScript. The `<input>` tag, is where we put in our text to be encoded. Our `<button>` tag is obviously, our button. The button has an "onClick" trigger attached, which calls "encode(text.value)" Here's an explanation:
1. encode(), is a function in encode.js, when the button is clicked, we call that function in JavaScript, which our JS Code will handle from there.
2. encode(), takes a parameter called "input". Our input is the value, of the `<input>` tag, which has a class and id of "text", thus we enter text.value!

There is also an empty `<p>` tag at the end with an id of "Output", this is the code our JS will edit, to show our output!


***
Let's also quickly talk about the "credits" div. You can see that there is a `<p>` tag that shows our text that you can see at the bottom of encode.html.
***

# The Code (Decoder Webpage)
<img width="588" alt="image" src="https://user-images.githubusercontent.com/93639973/224530741-e711c7d5-2755-41d0-8273-700468fa2f52.png">

# Explanation (Decoder Webpage)
As you can see, there is almost no difference between encode.html and decode.html! So I will list the changes between encode.html and decode.html.
1. `<title>` tag is different.
2. The first `<p>` tag in the body is different.
3. `<h1>` tag is different.
4. `<button>` tag is different.

Only 4 changes! If you look at encode.html and decode.html side-by-side in a browser, you can see how similar they are!
