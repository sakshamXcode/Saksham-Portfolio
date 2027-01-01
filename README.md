<img src=".github/banner.webp" alt="My first 3D portfolio" width="100%">

# Portfolio in 3D

**My first portfolio with real 3D in the browser:** a computer you can turn, a spinning earth and floating balls for the tools I use.

It is here as a step on the way. What I make today is at **[sakshamxcode.github.io](https://sakshamxcode.github.io)**.

## See it at work

<picture><source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset=".github/film-phone-still.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/film-still.webp"><source media="(max-width: 600px)" srcset=".github/film-phone.webp"><img src=".github/film.webp" width="100%" alt="Portfolio in 3D. What: My earlier portfolio: a computer and an earth as real 3D models, drawn by your browser. Why: A photo of a computer is flat. This one you can grab and turn. How: 1. The page opens with a computer. A real 3D model, drawn by your graphics card, not a photo. 2. Grab it and turn it. Three.js draws it again for every step of your hand. 3. Scroll, and every part moves in. Projects with their code, one card each. 4. Write me, next to a turning earth. The form arrives as an email. No server of my own is needed."></picture>

## Who it is for

<picture><source media="(max-width: 600px)" srcset=".github/use-phone.svg"><img src=".github/use.svg" width="100%" alt="Who it is for. Somebody who wants to start with 3D and needs a page that already works. A visitor who wants to play for a moment. A React developer who wants to see Three.js inside normal components."></picture>

## How it works

Real 3D models, drawn by the browser.

<picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Portfolio in 3D works: Open the page, then Load the models, then Draw them, then Turn and scroll, then Write to me. One example, A visitor grabs the computer: 1. The page opens. 2. The model of the computer is loaded, with all its parts. 3. Your graphics card draws it, many times a second. 4. You pull to the left, and it turns to the left. 5. At the end you write a message. It arrives as an email."></picture>

<details><summary>The same steps in words, with the files that do them</summary>

1. **Open the page.** <sub>you</sub> [`App.jsx`](src/App.jsx)
2. **Load the models.** A computer and an earth, glTF. <sub>Files</sub> [`Computers.jsx`](src/components/canvas/Computers.jsx)
3. **Draw them.** Three.js through React Three Fiber. <sub>screen</sub> [`Computers.jsx`](src/components/canvas/Computers.jsx)
4. **Turn and scroll.** You move the model, Framer Motion the rest. <sub>you</sub> [`SectionWrapper.jsx`](src/hoc/SectionWrapper.jsx)
5. **Write to me.** EmailJS sends the form. <sub>server</sub> [`Contact.jsx`](src/components/Contact.jsx)

</details>

## Built with

React, Three.js through React Three Fiber, Framer Motion, Tailwind CSS and EmailJS.

## Run it

```bash
git clone https://github.com/sakshamXcode/Saksham-Portfolio.git
cd Saksham-Portfolio
npm install --legacy-peer-deps
npm run dev
```

## Credit

The design and the base of the code come from the [3D portfolio tutorial](https://www.youtube.com/watch?v=0fYi8SGA20k) by [JavaScript Mastery](https://www.youtube.com/@javascriptmastery). I followed it to learn Three.js and filled it with my own content. The 3D models have their own licences, see [`public/desktop_pc/license.txt`](public/desktop_pc/license.txt) and [`public/planet/license.txt`](public/planet/license.txt).

---

More of my projects, and a small toy version of me that dances: **[sakshamxcode.github.io](https://sakshamxcode.github.io)**
