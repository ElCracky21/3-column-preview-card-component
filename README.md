# Frontend Mentor - 3-column preview card component solution

This is a solution to the [3-column preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#The-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)


## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![FINAL](./design/Final.png)


### Links

- Solution URL: [Solution URL here](https://github.com/ElCracky21/3-column-preview-card-component.git)
- Live Site URL: [Live site URL here](https://elcracky21.github.io/3-column-preview-card-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Desktop-first workflow

### What I learned
- **The hidden h1:** The design has no visible page title, but a page should have one h1, with the card titles as h2s underneath. So I added an h1 and hid it with CSS. The catch is that display: none also hides it from screen readers, so a "visually hidden" technique is the better way to keep it available to them.

- **Hover effects for keyboard users:** Hover only helps mouse users. I used :focus-visible to give keyboard users the same button look as hover, plus an outline, so they can see which link is selected when they tab through the page.

- **aria-label:** All three links say "Learn More", so I gave each one its own label, such as "Learn more about sedans". Screen reader users can then tell the links apart, even without the card around them.



### Useful resources
- **Google Fonts** - Used to load Lexend Deca and Big Shoulders.


### AI Collaboration

I used Claude as a tutor and code reviewer while building this project.

- **How I used it:** I shared my HTML, CSS and screenshots, and asked it to review them, explain concepts (semantic HTML, rem vs px, gap, aria-label, :focus-visible), help me write the media query and walk me through the Git and GitHub steps.

- **What worked well:** It explained the reasons behind each suggestion, and comparing my screenshots with the design helped me find spacing problems.

- **What didn't:** Some suggestions needed correcting. It assumed the cards were already flex columns and its first estimate of the icon size was off, so I took the real size from the SVG file. The spacing values were only starting points that I had to adjust by eye.


## Author

- Website - [El_Cracky](https://elcracky21.github.io/Social-Links-Profile/)
- Twitter - [@eziokwu_henry1](https://x.com/eziokwu_henry1)


