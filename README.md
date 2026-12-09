# My Portfolio

Personal portfolio website for **Nithish Sankara Narayanan S** (B.E. Computer Science & Engineering, National Engineering College, Kovilpatti).

Repository: [iamnithish19/My_Portfolio](https://github.com/iamnithish19/My_Portfolio)

Live Portfolio: https://iamnithish19.github.io/My_Portfolio/

## Running Locally

### Option 1: Using Node.js (zero dependencies)

```bash
npm start
```

Or directly:

```bash
node server.js
```

Then open `http://localhost:3000` in your browser (or set a custom port with `PORT=8080 node server.js`).

### Option 2: Using Python

```bash
python -m http.server 3000
```

## Project Structure

- `index.html` — Portfolio structure and sections (Hero, About, Skills, Education, Contact)
- `style.css` — Responsive dark theme styling and animations
- `script.js` — Particle canvas, typewriter effect, scroll reveal, skill bars, and contact form handler
- `profile.png` — Profile image
- `server.js` — Lightweight zero-dependency Node.js static file server
- `package.json` — Project metadata and `start`/`dev` scripts
