# The Mucus Tunnel

A retro arcade trivia game about cystic fibrosis. Answer six questions to dissolve the slime walls, escape the tunnel and spin the prize wheel.

## Play

Open `index.html` in any modern browser. Everything (graphics, sound, questions) lives in that one file; the only outside resource is two Google Fonts.

Controls: **Space** start/continue/spin · **1–4** or **A–D** answer · **M** mute · **R** restart · **F** fullscreen. Everything can also be clicked or tapped.

## Host on GitHub Pages

1. Create a new public repository and upload `index.html` (and this README) to the main branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute or two the game is live at `https://<your-username>.github.io/<repo-name>/`.

## Edit the questions

Open `index.html` and find `EDIT YOUR QUESTIONS HERE` near the top of the script. Each question has:

- `q`: the question
- `o`: the four options
- `a`: the index of the correct option (0 = first)
- `cap`: the caption shown on the reward screen
- `img`: optional image for the reward screen (see below)

## Use your own images

Put image files next to `index.html` (for example `images/q1.png`) and set `img:'images/q1.png'` for that question. Any question with an `img` shows your picture instead of the built-in animation.
