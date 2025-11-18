# Frontend Mentor - 3-Column Preview Card Component Solution

This is a solution to the [3-column preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAqN6). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Steps I followed](#steps-i-followed)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [https://github.com/zMyo-gg/3column](https://github.com/zMyo-gg/3column)
- Live Site URL: [https://zmyo-gg.github.io/3column/](https://zmyo-gg.github.io/3column/)

## My process

### Built with

- Semantic HTML5 markup
- CSS Flexbox for layout
- Mobile-first responsive design
- Google Fonts (Lexend Deca and Big Shoulders Display)
- HSL color values for flexible color management
- CSS transitions for smooth hover effects

### Steps I followed

- First, I analyzed the preview.jpg image and studied the style-guide.md to understand the color palette, typography, and layout requirements.
- I structured the HTML using semantic elements (`<article>` for each card, `<main>` for the container) to ensure accessibility and proper document structure.
- I implemented a flexible layout using CSS Flexbox with `flex: 1` to make each card equally distribute the available width on desktop.
- I applied the color scheme from the style guide:
  - Sedans: Gold 500 (hsl(31, 77%, 52%))
  - SUVs: Cyan 800 (hsl(184, 100%, 22%))
  - Luxury: Green 950 (hsl(179, 100%, 13%))
- I styled the typography using two font families:
  - **Big Shoulders Display** (700 weight) for card titles with uppercase text transformation
  - **Lexend Deca** (400 weight) for body copy and buttons
- I created responsive design with a mobile breakpoint at 768px where cards stack vertically, matching the mobile-design.jpg exactly.
- I implemented hover states on buttons that invert colors: background becomes transparent with a white border, text becomes white.
- I added proper spacing, padding, and a box shadow for depth on the desktop view.

### What I learned

- **Flexbox for Responsive Design:** Using `flex: 1` on children elements allows for equal distribution of space while maintaining flexibility across screen sizes.
- **HSL Color System:** Working with HSL values makes it easier to create consistent color schemes and adjust colors dynamically if needed.
- **Mobile-First Approach:** Starting with mobile styles and adding complexity for larger screens results in cleaner, more maintainable code.
- **Hover State Design:** Implementing meaningful hover states improves user experience and provides visual feedback for interactive elements.

### Continued development

- Add animation effects to the cards when they enter the viewport using CSS animations or JavaScript.
- Implement JavaScript functionality for the "Learn More" buttons to navigate to specific vehicle pages or modals.
- Explore CSS custom properties (variables) to make the color palette more maintainable across future projects.
- Consider adding a carousel or swiper effect for mobile devices to show one card at a time.

### Useful resources

- [MDN Flexbox Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout) - Essential for understanding flex containers and items for responsive layouts.
- [MDN Responsive Design](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design) - Best practices for creating responsive websites using media queries.
- [Frontend Mentor Style Guide](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-) - Provided exact color values, typography specifications, and design requirements.
- [Google Fonts - Lexend Deca](https://fonts.google.com/specimen/Lexend+Deca) - A readable sans-serif font perfect for body copy.
- [Google Fonts - Big Shoulders Display](https://fonts.google.com/specimen/Big+Shoulders+Display) - A bold display font ideal for headings and titles.

## Author

- Frontend Mentor - [zMyo-gg](https://www.frontendmentor.io/profile/zMyo-gg)
- Twitter/ X - [zMyo_gg](https://x.com/zMyo_gg)

## Acknowledgments

Thanks to the Frontend Mentor team for creating this challenge that helped me practice Flexbox fundamentals and responsive design principles.
