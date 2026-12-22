# Trellis demo

**Try it:** https://jalex929.github.io/trellis-demo/

Trellis is a Python course app I designed and built for a high school classroom. Students learn, practice and apply
one skill at a time, an adaptive engine picks easier or harder questions as they go, and every skill grows a plant
in their garden. Teachers get a live class dashboard, student profiles and a lesson companion for teaching from the
front of the room.

This repository is the public, browser-only demo. It is a built copy, not the source code.

## What to try

1. Open a finished lesson (Unit 4 is a good start) and press **Check my code**.
2. Open a plant in the garden and take a gold pot challenge.
3. Use the student picker in the demo bar to view a student who is stuck, then one who is flying ahead.
4. Switch to **Teacher** for the class dashboard, student timelines, the Questions view and the lesson companion.
5. Press **Reset** in the demo bar any time to start over.

## What is real and what is simulated

- **Real:** the student and teacher pages, the lesson flow, the code editor, the checks that grade student code, and
  Python itself, which runs in your browser.
- **Simulated:** the server. A local stand-in plays its part and saves to your browser only. Nothing is sent anywhere.
- **Stand-ins:** the real adaptive engine, the gold challenge question pool, the course answer keys and the teaching
  notes are private. Simplified versions run here instead, with the same inputs and outputs.
- **Demo-only content:** Units 1, 2 and 4, lessons 3.2 to 3.4 and the Unit 4 Mastery Check were written for this
  demo. They are the only lessons that show filled-in student code and sample solutions.
- **The class is fictional.** Every student, name, score and email address is made up. No real student data is in
  this demo.

## How it is built

- In class, Trellis runs on Google Apps Script with a Google Sheets data store, so a school can run it inside its own
  Google account.
- The pages are plain HTML, CSS and JavaScript with no framework.
- Student code runs in the browser with [Skulpt](https://skulpt.org), a Python interpreter written in JavaScript
  (MIT License).

## About

Designed and built by Jay Fox. More work at [jayfox.design](https://jayfox.design).

## License

Copyright (c) 2026 Jay Fox. **All rights reserved.** This is not open source. The code is here so you can see and try
the work. You may not copy, reuse, modify, redistribute or host it, in whole or in part, without my written
permission. See [LICENSE](LICENSE).
