# Frontend Mentor - Equalizer landing page solution

This is a mobile-first landing page for Equalizer, an audio equalizer app for iOS and Android. It was built for the [Equalizer landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/equalizer-landing-page-7VJ4gp3DE).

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
  - [AI collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

The challenge asks for a landing page that adapts to the user's screen size and provides hover states for interactive elements.

### Screenshot

![Full-page desktop screenshot of the Equalizer landing page at 1440 pixels wide](./screenshot.jpg)

### Links

- [Frontend Mentor challenge](https://www.frontendmentor.io/challenges/equalizer-landing-page-7VJ4gp3DE)
- [Source repository](https://github.com/jonghwascript/equalizer-landing-page)
- [GitHub Pages address](https://jonghwascript.github.io/equalizer-landing-page/) (deployment pending)

Open `index.html` in a browser to preview the site locally.

## My process

### Built with

- Semantic HTML
- CSS custom properties for typography, spacing, and colors
- Flexbox and CSS Grid
- Mobile-first layouts with breakpoints at `48em` and `80em`
- GitHub Actions workflow for GitHub Pages

### What I learned

- Placing the illustration and pricing card in the same grid area keeps the visual overlap while allowing the card's height to push the footer down as the text grows.
- With layered backgrounds, each image uses the size and position in the same comma-separated slot. A single `background-repeat: no-repeat` applies to all layers.
- Checking just before and after a breakpoint exposed a problem that was easy to miss at 1440px. Moving the desktop breakpoint to `80em` gave the wider pricing card room to clear the phone illustration.

### Continued development

- Add hover states and check keyboard focus indicators across all links.
- Replace placeholder download and social links with their intended destinations.
- Resolve horizontal scrolling at 375px and 768px when text size is doubled, and enlarge the social links' touch targets.

### Useful resources

- [The A11Y Project checklist](https://www.a11yproject.com/checklist/) for reviewing keyboard navigation, text resizing, and touch targets.
- [GitHub Pages workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) for configuring deployment of the static site.

### AI collaboration

I used Codex to review the responsive layout and accessibility, compare breakpoint behavior in Chrome, and help implement the Grid layout and GitHub Pages workflow.

## Author

- [jonghwascript on GitHub](https://github.com/jonghwascript)
