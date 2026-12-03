# Learnify — Online Learning Platform
## Web Dev I Lab Assignment 5 | Capstone – Responsive Website Project

### Theme
Online Learning Platform (Learnify)

### Project description
Learnify is a responsive static website for an online learning platform. It presents course discovery, subject categories, featured courses, instructor profiles, learner testimonials, pricing plans and a contact/inquiry form. The visual direction follows the online-learning sample shown in the assignment brief (page 4), with a branded navigation bar, course search, hero banner, popular category tiles and featured course cards with filter controls.

### Sections implemented
- Header and navigation with brand logo, course search, internal links, login/sign-up calls to action and mobile navigation.
- Skip-to-main-content accessibility link.
- Hero banner with headline, description, course search form and learning illustration.
- Popular Categories list presented as a responsive CSS Grid.
- Featured Courses with course cards, local SVG images, ratings, price and visual filter controls.
- Instructor cards.
- Student testimonials.
- Pricing plans.
- Contact/inquiry form with labels, placeholders and required fields.
- Footer with navigation and social links.

### Technologies
- HTML5 semantic elements: `header`, `nav`, `main`, `section`, `article`, `aside`, `form`, `footer`, `ul` and `li`.
- CSS3 only. No JavaScript, Bootstrap, React or other frameworks.
- Flexbox for navigation, alignment, filters and footer.
- CSS Grid for categories, courses, instructors, testimonials and pricing cards.
- CSS variables for colors, typography and reusable design values.
- Relative units and responsive sizing.
- Hover transitions and a `rise-in` keyframe animation.
- Local SVG illustrations in the `images/` folder, so the main artwork does not depend on third-party image hosting.

### Responsive breakpoints
- Desktop: 1024px and above.
- Tablet: up to 1023px and 768px.
- Mobile: 560px and below.
At tablet/mobile widths, the navigation changes to a compact menu, columns reduce, and content cards stack for readability.

### How to run
1. Extract the ZIP file.
2. Open the `LEARNIFY_Capstone_Lab5` folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. Resize the browser to test desktop, tablet and mobile layouts.

### Notes
- This is a front-end static academic demonstration.
- Course filter controls are visual-only because the assignment permits visual filters without JavaScript.
- The contact and search forms are HTML forms; there is no server-side processing or payment integration.
- Sample course prices, instructor details and testimonials are fictional demonstration content.

### Project structure
```text
LEARNIFY_Capstone_Lab5/
├── index.html
├── style.css
├── README.md
└── images/
    ├── hero-learning.svg
    ├── web-development.svg
    ├── python.svg
    ├── analytics.svg
    ├── avatar-a.svg
    ├── avatar-b.svg
    └── avatar-c.svg
```
