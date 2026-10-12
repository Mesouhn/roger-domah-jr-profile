Responsive Notes
Breakpoints tested

I tested the page in the browser device toolbar at 375px (mobile), 768px (tablet) and 1280px (desktop). There was no horizontal scrolling, no overlapping text, and the navigation worked at every size.

Flexbox vs. Grid
Flexbox is used for rows and columns of items: the nav bar, the header (photo beside the name) and the contact form fields.
Grid is used for two-dimensional layouts: the skills list and the two-column page layout on desktop.
Tailwind

Tailwind utilities style the header, navigation and contact form. My own CSS in style.css styles everything else (colours, typography, section cards, skills grid and footer) and uses mobile-first min-width media queries.