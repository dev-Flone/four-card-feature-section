# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![screenshot](ss/Desktop.png)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Flexbox
- CSS Grid

### What I learned

I mainly learned how CSS grid work. How to create the template and how to assigning area for it

To see how you can add code snippets, see below:

```css
.main-container .cards {
  height: 100%;
  display: grid;
  align-items: center;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(4, 1fr);
  gap: 2rem;
}
.main-container .cards .supervisor {
  grid-area: 2/1/4/2;
}
.main-container .cards .team-builder {
  grid-area: 1/2/3/3;
}
.main-container .cards .karma {
  grid-area: 3/2/5/3;
}
.main-container .cards .calculator {
  grid-area: 2/3/4/4;
}
```

## Author

- Frontend Mentor - [@dev-Flone](https://www.frontendmentor.io/profile/dev-Flone)
