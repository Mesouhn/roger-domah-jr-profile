
# Roger Domah Jr – Personal Portfolio

## 1. Project Overview

This project is a personal profile and mini-portfolio website developed as part of my Web Technologies coursework at Africa University.

The website introduces me, presents my academic background and interests in Computer Information Systems, and provides contact information.

## 2. Technologies Used

- **HTML5:** Used to create the structure and content of the website.
- **CSS3:** Used to style the website and create responsive layouts.
- **Tailwind CSS:** Used for utility-based styling, spacing and layout.
- **JavaScript:** Used to configure custom Tailwind CSS theme colours through the CDN setup.

## 3. Website Features

- Personal profile with a profile picture.
- Navigation links to different sections.
- About Me information.
- Article section describing my interest in Computer Information Systems.
- Contact information, including email and telephone links.
- Contact form with built-in HTML input validation.
- Responsive layout for mobile, tablet and desktop screens.

**Note:** The contact form currently demonstrates HTML form validation. It does not send messages to a backend service.

## 4. Project Files

| **File** | **Purpose** |
|---|---|
| `index.html` | Main webpage structure and content |
| `style.css` | Custom styling and responsive layouts |
| `profilepic.jpg` | Personal profile picture |
| `PROMPT_LOG.md` | Documents AI assistance and editing |
| `README.md` | Project documentation |

## 5. How to View the Website

1. Download or clone the project repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a web browser.
4. Alternatively, use the Live Server extension in Visual Studio Code.

## 6. Responsive Design Notes

### 6.1 Breakpoints Tested

I tested my portfolio website using the browser's device toolbar at three different screen widths:

- **375px – Mobile:** Checked that the content fits smaller screens and navigation links remain accessible.
- **768px – Tablet:** Checked spacing, typography and layout adjustments.
- **1280px – Desktop:** Checked the wider two-column layout and overall page presentation.

The website displayed correctly at these sizes, with no horizontal scrolling, overlapping text or navigation problems.

### 6.2 Flexbox vs. CSS Grid

**Flexbox**

Flexbox is used for one-dimensional layouts, where elements are arranged in rows or columns. In my project, I used it for:

- Aligning my profile picture beside my personal information in the header.
- Arranging navigation links.
- Organising the contact form fields vertically using Tailwind CSS utilities.

**CSS Grid**

CSS Grid is used for two-dimensional layouts involving rows and columns. In my project, I used it for:

- Creating a two-column layout for the Home and About sections on desktop screens.
- Allowing the Article and Contact sections to span both columns.
- Organising the page content in a structured and responsive layout.

### 6.3 Tailwind CSS

I used Tailwind CSS utility classes to style parts of my website, including the navigation bar, spacing, header elements and contact form.

I also created a custom stylesheet (`style.css`) to control the website's colours, typography, section cards, footer, responsive layouts and other visual elements.

### 6.4 Mobile-First Responsive Design

My CSS uses a mobile-first approach. The default styles are designed for smaller screens, while media queries adjust the layout for larger devices.

I used the following breakpoints:

- **768px** for tablets.
- **1280px** for desktop screens.

This approach helps make the portfolio accessible and usable across different screen sizes.

## 7. AI Tools Used

ChatGPT was used to assist with improving the biography, reviewing HTML structure, explaining CSS concepts and supporting the development process.

The AI-generated suggestions were reviewed and edited to suit my project and personal information. Details of the AI assistance are provided in `PROMPT_LOG.md`.

## 8. Author

**Roger Domah Jr.**

Computer Information Systems Student

Africa University, Zimbabwe.
