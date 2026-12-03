# Hotel_website: Multi-Page Hotel Website

A multi-page hotel website (**Home**, **About**, **Contact**) built with **semantic HTML5** and **CSS3 floats**. The project practises structuring content with meaningful elements, building a consistent layout across several pages, and linking pages together with shared navigation.

## Overview
Hotel_website presents a hotel across three linked pages. Visitors can learn about the hotel on the home page, read more about it on the about page, and find ways to get in touch on the contact page. The site uses plain HTML and CSS only, with no frameworks, libraries, or build tools.

## Pages
| Page | File | Purpose |
|------|------|---------|
| Home | `index.html` | Landing page introducing the hotel and its main highlights |
| About | `about.html` | Background information about the hotel and what it offers |
| Contact | `contact.html` | Contact details and ways to reach the hotel |

## Features
- **Three linked pages** with a consistent navigation bar on each
- **Semantic HTML5 structure** using elements such as `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, and `<footer>`
- **Float-based CSS layout** for columns and page sections
- **Shared stylesheet** in the `css/` folder, keeping styling consistent across pages
- **Image assets** organised in the `img/` folder
- **No dependencies:** runs directly in any modern browser

## Project Structure
```
Hotel_website/
├── css/            # Stylesheet(s) for layout, typography, and colours
├── img/            # Images used across the pages
├── index.html      # Home page
├── about.html      # About page
├── contact.html    # Contact page
└── README.md       # Project documentation
```

## Layout Approach
- Each page follows the same overall structure: header with navigation, main content area, and footer.
- Columns and content blocks are positioned using CSS `float`, with `clear` rules (or a clearfix) applied so containers wrap their floated children correctly.
- Typography, colours, spacing, and navigation styles are defined once in the shared stylesheet and reused on every page.

## Accessibility Considerations
- **Semantic Markup:** Meaningful HTML5 elements let assistive technologies understand and navigate the page structure.
- **Image Alt Text:** Images use descriptive `alt` attributes so their content is conveyed to screen reader users.
- **Keyboard-Friendly Navigation:** Navigation uses standard anchor (`<a>`) elements, reachable with `Tab` and activated with `Enter`.
- **Consistent Structure:** Every page uses the same layout and navigation order, making the site predictable to move through.
- **Readable Text:** Text and background colours are chosen to stay legible.

## Things Learned
- **Semantic HTML5:** Choosing elements like `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>` over generic `<div>`s makes the code easier to read and better for accessibility and SEO.
- **Multi-page structure:** Linking separate HTML files with relative paths, and keeping the navigation identical on every page.
- **CSS floats:** How `float` takes elements out of the normal flow, how to build multi-column layouts with it, and why parent containers collapse without a clearfix or `clear`.
- **The box model:** How width, padding, border, and margin combine, and how `box-sizing: border-box` keeps column widths predictable.
- **Shared stylesheets:** Linking one CSS file across several pages to keep the design consistent and avoid repeating code.
- **File organisation:** Separating CSS and images into their own folders (`css/`, `img/`) to keep the project tidy.
- **Relative paths:** Getting links, images, and stylesheet references right between the root folder and subfolders.
- **Styling navigation:** Turning a list of links into a horizontal navigation bar and styling hover and active states.
- **Git and GitHub:** Initialising a repository, committing, and pushing a project to GitHub, plus documenting it with a README.
- **Limits of floats:** Floats work, but they are fiddly compared with modern tools like Flexbox and Grid, which is what I plan to use next.

## Setup Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/Mathias-Nerd/Hotel_website.git
   ```
2. Open the project folder:
   ```bash
   cd Hotel_website
   ```
3. Open `index.html` in your browser to view the site. Use the navigation links to move between the Home, About, and Contact pages.

## Technologies Used
- **HTML5:** semantic page structure
- **CSS3:** styling and float-based layout

## Possible Improvements
- Rebuild the layout with Flexbox or CSS Grid for easier maintenance
- Add responsive design with media queries for phones and tablets
- Add a rooms and pricing page with a booking enquiry form
- Add form validation on the contact page
- Add an image gallery section
- Improve accessibility further with skip links and visible focus styles

## Author
**Mathias-Nerd**
GitHub: [github.com/Mathias-Nerd](https://github.com/Mathias-Nerd)
