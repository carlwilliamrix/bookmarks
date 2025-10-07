# Project Constitution: Static Web App

This document outlines the core principles and technical specifications for this project.

## 1. Project Type

This project is a **Static Web Application**. It will consist of HTML, CSS, and JavaScript files that can be served directly from a web server without any server-side processing.

## 2. File Structure

The project must adhere to the following file structure:

-   `index.html`: The main entry point of the application. It must be located in the root directory.
-   `/styles/`: This directory will contain all CSS files for styling the application. A main stylesheet (e.g., `main.css`) should be linked from `index.html`.
-   `/scripts/`: This directory will contain all JavaScript files for application logic and interactivity. A main script file (e.g., `app.js`) should be linked from `index.html`.
-   `/assets/`: This directory will contain all static assets like images, fonts, etc.

## 3. Core Technologies

-   **HTML5**: For content structure and semantics.
-   **CSS3**: For styling and layout.
-   **JavaScript (ES6+)**: For interactivity and client-side logic.

No server-side languages (like PHP, Node.js, Python, etc.) or databases are required for the core application.

## 4. Dependencies

-   No external JavaScript frameworks (like React, Vue, Angular) are required by default. If used, they must be included in the project's dependency management.
-   No CSS frameworks (like Bootstrap, Tailwind) are required by default.

## 5. Build & Deployment

-   The application must be buildable into a distributable format (e.g., a `dist` or `build` folder).
-   The application must be deployable to any static web hosting service (e.g., GitHub Pages, Netlify, Vercel).

## 6. Guiding Principles

-   **Simplicity**: Keep the architecture and codebase as simple as possible.
-   **Performance**: Optimize for fast loading times.
-   **Accessibility**: Ensure the application is accessible to all users.