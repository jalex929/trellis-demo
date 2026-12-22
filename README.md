# Trellis demo

**Try it:** https://jalex929.github.io/trellis-demo/

Trellis is a Python course app I designed and built for a high school classroom. Students learn, practice and apply
one skill at a time, an adaptive engine picks easier or harder questions as they go, and every skill grows a plant
in their garden. Teachers get a live class dashboard, student profiles and a lesson companion for teaching from the
front of the room.

This repository is the public, browser-only demo. It is a built copy, not the source code.

## What to try

1. Press **Tour** in the demo bar for a short guided tour.
2. Pick up where SnackOverfl0w left off (lesson 5.3), or open a finished lesson and press **Check my code**.
3. Open a plant in the garden and look for the gold challenge.
4. Switch to **Teacher** to see the whole class: the dashboard, student timelines, the Questions view and the lesson
   companion.
5. Press **Reset** in the demo bar any time to start over.

## What is real and what is simulated

- **Real:** the student and teacher pages, the lesson flow, the code editor, the checks that grade student code, and
  Python itself, which runs in your browser.
- **Simulated:** the server. A stand-in saves to your browser only. Nothing is sent anywhere.
- **Simplified:** the adaptive engine, the gold challenge questions and the teaching notes are private. Simpler
  versions with the same inputs and outputs run here.
- **Units 1 to 5 are open.** You are SnackOverfl0w, partway into Unit 5. Each unit opens when the one before it is
  finished, by the same rule the classroom uses. Units 6 to 10 are a preview of the rest of the course and stay locked.
- **The class is fictional.** Every student, name, score and email address is made up.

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
