# Reflection 

## Contents

1. [Introduction](#Introduction)
2. [Goals and Planning](#goals-and-planning)
3. [Development Process](#development-process)
4. [Challenges](#Challenges)
5. [Future Improvements](#future-improvements)
6. [Conclusion](#conclusion)

## Introduction 

### Motivation 

**`Gyza`** taken from **Pyramids of `Giza`**, as inspiration because like **Ancient Giza** rich in art and **Glyphs**, communicated the 
secrets and lifestyle of ancient Egypt, **Gyza** showcases **modern hieroglyphs**, communicating thoughts and ideas. 

My initial motivation was to build a website because I wanted to learn how to bring an idea to life. I wanted to learn that skill 
because I would like to be self-sufficient to prototype an idea if I have one. Secondly, I wanted to incorporate a core **cybersecurity** concept
that I would learn from throughout developing this project. I have some experience with web application pentesting and I wanted to 
try building something, having known what are some common vulnerabilities, and how I would have **hardened** the app against them.

I was interested in **Cryptography** at the time, and after experimenting with different ideas, I finally landed on **Steganography**
where I could securely hide data inside of an image. 

## Goals and Planning

### Vision
- I intended to build a **secure** full-stack platform where users can create and share visually striking images that secretly contain encrypted 
personal stories or messages. Using steganography, the app hides text within the pixels of images— like modern-day hieroglyphs.
These "glyphs" are publicly viewable, but only those with the secret can unlock and read the hidden content. Inspired by the mystery 
of ancient Giza, Gyza brings a new kind of storytelling to the digital age—where art becomes a vessel for secret expression.

### Initial features and ideas
- I initially had many features mapped out, so not only, the core functionalities to create, decrypt and share `glyphs` but also 
AI image Generation, user interactions, comments, and more. Now looking back, it was a steep learning curve, and I would take much less
time building any of these features now than I would have when I started. I focused on core features and tried to implement them 
**super securely** and well.

### Timeline
I divided the project into 3 main parts:
- `gyza` :core-module – This is the core steganography logic on
  - 1 week
- `backend` - Built on `django`. 
  - 1 week of learning through documentation
  - 1 week to create basic architecture. 
  - 2-3 weeks of fixing issues and adding small features.
- `frontend` - I used `React.js`.
  - 2 weeks of learning and implementation 
  - 1-2 weeks of minor fixes and improvements

## Development Process 

- `gyza` :core-module – This is the core steganography logic on 
  - plaintext -> cipher -> Glyph,
  - Glyph -> cipher -> plaintext
  <br />
  - I used `python`, therefore I could focus on making the logic more secure and less on the code. The secret is in always in memory
during encryption and decryption. You can find out more about the algorithm on my GitHub.
- `backend` - I used django, becasue it is very robust and can create enterprise-grade web applications. So for two reasons:
  - Robust and Scalable
  - Batteries-included architecture: built-in support for database management, admin panel, auth frameworks

This was a very steep learning curve, and I learned mostly directly through the documentation. I had so many 'why' questions in the beginning
and eventually understood the core concepts. Looking back, I can see why django is elegant with built-in features that are super customizable.

- `frontend` - I used React.js, because it is a great starting place to learn frontend frameworks, and of course, scalable, capable
of building enterprise-grade web applications. 

I knew basic JavaScript, however, over the course of this project I was forced to learn new React concepts, like Context, Hooks, Events, and more.
I did the project in TypeScript finally because, why not? It was also fun designing UI components in a way since I used AI for designs and ideas.
Finally, creating a logo gave the project an identity. 

Personally, this was the hardest part of my project, and I will expand on that in the next section. 

### Challenges 

There were 2 big challenges for me in this project:

1. Django learning curve
I tell you the truth when I say, I sat down and went through the django documentation, no tutorials for 3 hours a day for an entire week
to have the most basic understanding of core-django. One needs a certain level of knowledge about django to start building your own projects.
It was totally worth it because I have a better understanding of how django handles Authorization, built security and validation, and
obviously its development process. 
2. React.js - JWT Token management and Persistent UserContext
If you take a look at my project, you will see that I tried my best to securely manage `access` and `refresh` tokens. I was trying to
implement this feature for days and couldn't figure out even after watching many tutorials. This was also partly because I was trying to code 
an `axios.interceptor` to track token state and a `UserContext` to track AuthState. Currently, I store the `UserData` and `access_token` 
in localstorage, and `refresh_token` in an HttpOnly Cookie. The interceptor automatically handles access_token expiry, and the UserContext
keeps track of he LoggedInState/AuthState. 

It was hard but, eventually after persisting, I understood how it all works together and implemented it accordingly.

## Future Improvements

Okay, so this project is still development stage and not production. There are some straight-forward security improvements and additional features.

1. Features
   1. AI Image generation based on the hidden plaintext—A GenAI model with consistent artstyle, that generates abstract art based 
on the plaintext, so the glyph actually communicates its secret through at a certain level.
   2. Settings page - Edit User avatar, change username, change password etc.
   3. User interactions – Comments, likes, and more.

2. Security improvements (Production)
   1. SSL/TLS Certificates: HTTPS-vulnerable to MiTM attacks, and everything falls apart.
   2. Improved gyza-algorithm maybe?

## Conclusion 

Building Gyza has been one of the most rewarding technical experiences I’ve had so far. Not only did it challenge me to learn new 
frameworks like Django and React from scratch, but it also pushed me to think deeply about topics like security, authentication, and
user experience. What started as a simple idea about hiding messages in images evolved into a full-stack web application with a secure 
backend, dynamic frontend, and an original cryptographic core module. This project also gave me insight into real-world development practices: 
modular design, documentation, token management, form handling, and secure communication between systems. Most importantly, 
while there are many ways this project can evolve, I’m proud of what I’ve built, and more importantly, how much I’ve learned through 
it. I now feel better prepared to take on more advanced and collaborative software projects with a strong foundation in both frontend and
backend development. It taught me how to be resourceful—reading documentation, troubleshooting deeply, and using AI tools when needed to speed up the process.




