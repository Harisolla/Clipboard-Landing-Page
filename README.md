# Frontend Mentor - Clipboard landing page solution

This is my solution to the [Clipboard landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/clipboard-landing-page-5cc9bccd6c4c91111378ecb9). The goal was to build a responsive landing page that matches the provided desktop and mobile designs as closely as possible.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size
- See hover states for all interactive elements on the page
- Navigate interactive elements with visible keyboard focus states

### Screenshot

![Clipboard landing page preview](./preview.jpg)

### Links

- Solution URL: [Frontend Mentor solution](https://www.frontendmentor.io/solutions/responsive-clipboard-landing-page-using-css-grid-and-flexbox-a1LYZMtkW2)
- Live Site URL: [Clipboard landing page](https://harisolla.github.io/Clipboard-Landing-Page/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties from the provided style guide
- Flexbox
- CSS Grid
- Responsive media queries
- Desktop-first styling with mobile and tablet adjustments
- Keyboard-accessible focus states

### What I learned

While building this project, I practiced organizing a full landing page into reusable sections like the hero, feature area, workflow cards, brand logos, call-to-action area, and footer.

One important thing I learned was that responsive design is not only about mobile and desktop. Tablet sizes can reveal layout issues too, so I added extra breakpoints where the content started to feel cramped.

```css
@media screen and (max-width: 1100px) {
  .split-layout {
    grid-template-columns: 1fr;
  }

  .features {
    margin-left: 0;
  }
}
```

I also learned the difference between centering an element and centering the text inside that element. Flexbox can center the heading box, but `text-align: center` is still needed to center the heading text itself.

```css
.hero-container h1 {
  text-align: center;
}
```

Another useful improvement was adding `:focus-visible` styles so keyboard users can see which link or button is currently selected.

```css
.btn:focus-visible,
.footer-links a:focus-visible,
.footer-socials a:focus-visible {
  outline: 3px solid rgb(38, 186, 164);
  outline-offset: 4px;
}
```

### Continued development

I want to keep improving how I choose breakpoints based on the design instead of relying on only one mobile breakpoint. I also want to get more comfortable with spacing systems, image positioning, and making sure layouts work well across common tablet sizes like iPad Mini, iPad Air, and iPad Pro.

### Useful resources

- [MDN Web Docs - CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) - Helped with understanding grid layouts and when to change columns at different screen sizes.
- [MDN Web Docs - Flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox) - Useful for aligning buttons, footer content, and section elements.
- [MDN Web Docs - :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - Helped with adding better keyboard focus styles.
- [Frontend Mentor community](https://www.frontendmentor.io/community) - A helpful place to compare approaches and ask for feedback.

### AI Collaboration

I used AI assistance while reviewing and debugging the project. The AI helped me identify inconsistencies in my HTML and CSS, including image paths, responsive breakpoints, text alignment, footer class naming, and focus states.

Instead of copying a complete solution, I worked through the issues one by one so I could understand why each change mattered and how to debug similar problems in future projects.

## Author

- Frontend Mentor - [@Harisolla](https://www.frontendmentor.io/profile/Harisolla)
