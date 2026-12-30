<img src=".github/banner.webp" alt="My first 3D portfolio" width="100%">

# Portfolio in 3D

**My first portfolio with real 3D in the browser:** a computer you can turn, a spinning earth and floating balls for the tools I use.

It is here as a step on the way. What I make today is at **[sakshamxcode.github.io](https://sakshamxcode.github.io)**.

## How it works

Real 3D models, drawn by the browser.

<a href=".github/flow.svg"><picture><source media="(max-width: 600px)" srcset=".github/flow-phone.svg"><img src=".github/flow.svg" width="100%" alt="How Portfolio in 3D works: Open the page, then Load the models, then Draw them, then Turn and scroll, then Write to me"></picture></a>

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
