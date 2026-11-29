# Caelan South Portfolio

## Live website

[View the portfolio](https://caesoul05.github.io/Module6PortfolioWebsite/)

## How the website works

This is a static website built with HTML, CSS, and vanilla JavaScript. The browser loads `index.html`, which links to `style.css` for the layout and appearance and `script.js` for interactive behavior. No build step or package installation is required.

The page is organized into four sections:

- **Home** introduces the portfolio and links to the projects and contact sections.
- **About** describes the developer and highlights skills.
- **Projects** presents three project cards with screenshots, summaries, and links to each live site and source repository.
- **Contact** displays contact information.

The JavaScript adds the current year to the footer, toggles the navigation menu on smaller screens, updates the active navigation item as the visitor scrolls, and reveals content as it enters the viewport. If reduced motion is enabled in the visitor's system settings, the reveal animation is skipped.

Has been tested on a mobile phone and the site is working and responsive.

The CSS provides the dark theme, responsive layouts, and mobile breakpoints. Project screenshots are stored alongside the HTML and referenced using relative file paths, so they load both locally and when hosted.

The contact section has placeholder information on purpose, since this is for an assignment and I do not intend to share this website. If I ever do, I will update it to have my contact info.

## Files

```
Portfolio project/
├── index.html
├── style.css
├── script.js
├── webclassAPI.png
├── webclassPersonal.png
└── webclassSPA.png
```

- `index.html` — page structure, content, and project links
- `style.css` — theme, layout, responsive rules, and animations
- `script.js` — menu, scroll-based navigation, reveal effects, and footer year
- `webclass*.png` — screenshots shown in the project cards

## Deployment steps

1 - Code was developed in Visual Studio Code then uploaded to github.

2 - Code was then uploaded as a live site via github-pages

3 - Edits are made in Visual studio code for testing, then redone in github
