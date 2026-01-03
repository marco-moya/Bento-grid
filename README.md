# Frontend Mentor - Bento grid solution

This is a solution to the [Bento grid challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/bento-grid-RMydElrlOj). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size

### Screenshot

### Bento grid solution mobile
![Bento grid solution mobile](./design/bento-grid-mobile.png)

### Bento grid solution desktop
![Bento grid solution desktop](./design/bento-grid-desktop.png)

### Links

- Solution URL: [GitHub](https://github.com/marco-moya/Bento-grid)
- Live Site URL: [GitHub Page](https://marco-moya.github.io/Bento-grid)

## My process

### Built with

- Semantic HTML5 markup
- SCSS (Sass) with custom variables and mixins
- CSS Grid for the bento layout
- Flexbox for component alignment
- Mobile-first workflow
- BEM naming convention
- Custom `@font-face` for DM Sans typography

### What I learned

This project was a great opportunity to practice CSS Grid with named template areas, which made creating the complex bento layout much more intuitive. I used `grid-template-areas` to define the desktop layout:

```scss
grid-template-areas: 
  "create hero hero timing"
  "create platforms schedule timing"
  "ai platforms schedule timing"
  "ai audience growth growth";
```

I also created reusable SCSS mixins to keep my code DRY and maintainable:

```scss
@mixin content-center($direction: column, $justify: center, $align: center) {
  display: flex;
  flex-direction: $direction;
  justify-content: $justify;
  align-items: $align;
}

@mixin respond-to($breakpoint) {
  @if ($breakpoint == desktop) {
    @media (min-width: 62rem) {@content};
  }
}
```

Using SCSS variables for the color palette helped maintain consistency throughout the project:

```scss
$purple-100: hsl(254, 88%, 90%);
$purple-500: hsl(256, 67%, 59%);
$yellow-100: hsl(31, 66%, 93%);
$yellow-500: hsl(39, 100%, 71%);
```

### Continued development

I want to continue improving my skills with:
- CSS Grid advanced techniques like `subgrid`
- More complex responsive layouts without media queries using `clamp()` and container queries
- Accessibility best practices for grid-based layouts

### Useful resources

- [CSS-Tricks Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) - An excellent reference for CSS Grid properties and techniques.
- [Sass Documentation](https://sass-lang.com/documentation/) - The official Sass docs helped me understand mixins and variables better.

## Author

- Frontend Mentor - [@marco-moya](https://www.frontendmentor.io/profile/marco-moya)

