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
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

This is a responsive web development challenge where I built a four-card feature section using a Mobile-First workflow and CSS Grid. Since I tackled this challenge without using the premium Figma design files, I focused heavily on replicating the visual proportions, spacing, and layout transitions purely by eye.

### What to look for
When reviewing the live site or screenshots, please note how the layout transitions smoothly from a single-column mobile view into a 3-column asymmetric grid layout on desktop screens (above 1200px), keeping the cards perfectly aligned and responsive.

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size (Mobile, Tablet, and Desktop).

### Screenshot

![Solution Screenshot](./images/screenshot.png)

### Links

- Solution URL: (https://github.com/doomyhub229/-16Four-card-feature-section/tree/main)
- Live Site URL: (https://doomyhub229.github.io/-16Four-card-feature-section/)

## My process

### Built with

- Semantic HTML5 markup
- CSS Custom Properties (Variables)
- Flexbox (for general layout and base mobile stacking)
- CSS Grid (for complex multi-column responsive structures)
- Mobile-first workflow

### What I learned

During this project, I learned how crucial a **Mobile-First workflow** is. Building the mobile design first and then applying `@media queries` for larger screens prevents layout breaking and keeps the code maintainable.

I also mastered nesting elements directly inside a grid container rather than using extra wrapper divs (`.column`). This gave me full control over individual item placement on tablet and desktop using `grid-row` and `grid-column`.

Here is the CSS Grid approach I used to position the asymmetric desktop layout perfectly:

```css
@media only screen and (min-width: 1200px) {
    .card-wrapper {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        grid-template-rows: repeat(4, 1fr);
        gap: 1.875rem;
        align-items: center;
    }

    .card-cyan { 
        grid-column: 1;
        grid-row: 2 / 4; 
    }
    .card-red { 
        grid-column: 2;
        grid-row: 1 / 3; 
    }
    .card-orange { 
        grid-column: 2;
        grid-row: 3 / 5; 
    }
    .card-blue { 
        grid-column: 3;
        grid-row: 2 / 4; 
    }
}
```
### Continued development

I want to continue focusing on advanced CSS Grid techniques, specifically learning more about grid template areas. I also want to dive deeper into responsive typography and fluid spacing to minimize the number of media queries needed between breakpoints.

### AI Collaboration

I collaborated closely with an AI assistant to debug and optimize the layout responsiveness. 

- **Tools Used:** Gemini / Claude.
- **How I used it:** I used the AI to review my HTML structural choices and to help implement a clean grid solution for the tricky tablet layout. When cards misaligned or floated incorrectly, we debugged the issue step-by-step using visual inspection.
- **What worked well:** The AI was excellent at recognizing structural limitations (like intermediate wrapper column divs) and providing clean CSS alternatives (`justify-self`, `grid-row`) that aligned the design perfectly with the Figma files.

## Author

* **GitHub** - [@doomyhub229](https://github.com/doomyhub229)
* **Frontend Mentor** -  [@doomyhub229](https://www.frontendmentor.io/profile/doomyhub229)