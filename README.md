# Responsive Web Design Certification Projects

This repository contains a collection of small, standalone HTML projects created while practicing concepts from freeCodeCamp's Responsive Web Design curriculum. Each page demonstrates a different kind of web interface, from a product landing page to a technical documentation layout.

Each project has its own folder containing an `index.html` entry point. There is no shared application, build system, or package installation step.

## Projects

### Product Landing Page

**File:** [`Product-Landing-Page/index.html`](./Product-Landing-Page/index.html)

A sample landing page for **NovaSound** headphones. It introduces product features, embeds a YouTube product demo, and includes an email subscription form. The page uses semantic sections and navigation links that jump to the features, demo, and signup areas.

The subscription form is configured to submit to freeCodeCamp's email-submit endpoint. The embedded video and logo image require an internet connection.

### Technical Documentation Page

**File:** [`Technical-Documentation-Page/index.html`](./Technical-Documentation-Page/index.html)

A documentation-style page introducing core web development topics: HTML, CSS, JavaScript, and deployment. It has a navigation menu linking to each documentation section and includes short examples of markup, CSS rules, JavaScript, and Git commands.

### Survey Form

**File:** [`Survey-Form/index.html`](./Survey-Form/index.html)

A themed feedback form for a fictional space voyage. It demonstrates common form controls, including required text and email inputs, a number field with a range, a dropdown, radio buttons, checkboxes, and a comments area.

The form currently has no submission endpoint or client-side handling, so it is a visual and HTML form-controls example rather than a working data-collection service.

### Playing Cards

**File:** [`Page-of-Playing-Cards/index.html`](./Page-of-Playing-Cards/index.html)

A small playing-card display containing three sample cards: the ace of spades, king of hearts, and queen of diamonds. The page's HTML separates card corners and center suit symbols into elements that can be styled into a card layout.

### Book Inventory

**File:** [`Book-Inventory-App/index.html`](./Book-Inventory-App/index.html)

A static book inventory table with sample titles, authors, categories, reading statuses, and rating indicators. It provides example data for books that are read, in progress, or still to be read; it does not currently include interactive inventory management.

## Repository contents

```text
.
├── Book-Inventory-App/
│   └── index.html
├── Page-of-Playing-Cards/
│   └── index.html
├── Product-Landing-Page/
│   └── index.html
├── Survey-Form/
│   └── index.html
├── Technical-Documentation-Page/
│   └── index.html
└── README.md
```

## Technologies and features

- HTML5 document structure and semantic elements
- Links between page sections and navigation elements
- Tables and common form controls
- External media in the product landing page

These are static examples. No JavaScript application, backend, package manager, or automated build is included.

## Previewing the projects

Open a project's `index.html` directly in a modern web browser. For example, open `Product-Landing-Page/index.html` to preview the landing page. A local static-file server can also be used if preferred.

## Styling and current limitations

The HTML pages reference external stylesheets (`styles.css` or `style.css`), but those stylesheet files are not currently present in this repository. As a result, the pages may appear largely unstyled when opened. Add the corresponding CSS files if you want to restore the intended layouts and responsive presentation.

The landing page also depends on an external logo image and YouTube embed, which may not load without an internet connection. Its signup form targets a freeCodeCamp endpoint, while the survey form has no configured submission behavior.
