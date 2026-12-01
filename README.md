
## Responsive Notes

### 1. Breakpoints Tested

I tested my portfolio website using the browser's device toolbar at three screen widths:

- **375px – Mobile:** Checked that the content fits smaller screens, navigation links remain accessible, and the contact form does not overflow.
- **768px – Tablet:** Checked the header alignment, spacing, typography, and overall layout.
- **1280px – Desktop:** Checked the two-column CSS Grid layout and the presentation of the Article and Contact sections.

The website displayed correctly at all three screen sizes, without horizontal scrolling, overlapping text, or broken navigation.

### 2. Flexbox Layout

I used Flexbox for the profile header and navigation layout.

- The profile header uses Tailwind Flexbox utilities to align the profile image and personal information.
- The navigation uses Flexbox to arrange links, allow wrapping, and maintain consistent spacing.
- Flexbox makes these sections adaptable to different screen sizes.

### 3. CSS Grid Layout

I used CSS Grid in the main content area for desktop screens.

The layout uses:

- `grid-template-columns: repeat(2, minmax(0, 1fr))`
- `gap` for consistent spacing.
- `grid-column: 1 / -1` to make the Article and Contact sections span both columns.

This creates a structured two-column layout on larger screens while maintaining a single-column layout on smaller screens.

### 4. Tailwind CSS Utilities

I used Tailwind CSS utilities in the following sections:

- **Profile Header:** Uses `flex`, `flex-col`, `items-center`, `gap-4`, `sm:flex-row`, and `sm:text-left`.
- **Navigation:** Uses `flex`, `flex-wrap`, `justify-center`, `gap-x-6`, and responsive `md:` utilities.
- **Contact Form:** Uses `flex`, `flex-col`, `gap-4`, and `w-full`.
- **Submit Button:** Uses `sm:w-auto` and `sm:self-start` for responsive positioning.

### 5. CSS and Tailwind Integration

I used an external `style.css` file to manage the website's colour scheme, typography, box model, section styling, form appearance, and custom media queries.

Tailwind CSS utilities handle selected layout and responsive styling in the HTML.

This separation keeps the project organised and avoids unnecessary duplication of styling responsibilities.

### 6. Mobile-First Design

The website uses a mobile-first approach. Base styles are applied to smaller screens first, followed by custom media queries at 768px and 1280px.

This ensures that the portfolio adapts to mobile phones, tablets, and desktop computers.

### 7. Testing and Code Quality

I tested the website at 375px, 768px, and 1280px using the browser's device toolbar.

I also checked the navigation, contact form, image display, and page layout.
