# Frontend Mentor - 3-column preview card component solution

This is a solution to the [3-column preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![desktop](./screenshots/desktop.png)
![tablet](./screenshots/tablet.png)
![mobile](./screenshots/mobile.png)

### Links

- Solution URL: [github repo](https://github.com/Kristina2025/FM9-3-column-preview-card-component)
- Live Site URL: [solution on Netlify](https://fm9-3-column-preview-cards-component.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

This project didn't include an h1 element, so I added a visually hidden heading to improve accessibility for screanreaders. The utility class below removes the element from the visual layout but keeps it available for screenreaders:

```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

I initially used the "nth-of-type" pseudo-class, but realized that it's less maintable long-term. If the cards are reordered, added, or removed, my styles will breakd. I added classes to my HTML and styled my components through that.

### Continued development

Right now my card jumps from one layout to another at the specific breakpoints. I'd like it to me more fluid when it comes to its size. I need to learn how to achieve this.

### AI Collaboration

I don't use AI to generate code for me. I only use it clarify some things for me, and give me suggestions as to how I can improve my code at the very end.

## Author

- Frontend Mentor - [@Kristina2025](https://www.frontendmentor.io/profile/Kristina2025)
