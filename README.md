# cystic-fibrosis-crism
This is a super simple video game I generated with Claude for my final project in 7.012 Introductory Biology (Disease). 

# The Mucus Tunnel

A retro arcade trivia game about cystic fibrosis. Answer six questions to dissolve the slime walls, escape the tunnel and spin the prize wheel.

## Play

Open `index.html` in any modern browser. Everything (graphics, sound, questions) lives in that one file; the only outside resource is two Google Fonts.

Controls: **Space** start/continue/spin · **1–4** or **A–D** answer · **M** mute · **R** restart · **F** fullscreen. Everything can also be clicked or tapped.

## Edit the questions

Open `index.html` and find `EDIT YOUR QUESTIONS HERE` near the top of the script. Each question has:

- `q`: the question
- `o`: the four options
- `a`: the index of the correct option (0 = first)
- `cap`: the caption shown on the reward screen
- `img`: optional image for the reward screen (see below)

## Use your own images

Put image files next to `index.html` (for example `images/q1.png`) and set `img:'images/q1.png'` for that question. Any question with an `img` shows your picture instead of the built-in animation.
