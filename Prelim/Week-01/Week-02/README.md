# Hands-On Activity 02: Student Academic Dashboard (Bootstrap 5)

## Activity Description
Part 1 of the Student Academic Dashboard upgrade for Programming II (BSIT - 1st Year, Prelim, Week 02). This activity converts the Week 1 HTML and CSS dashboard into a responsive, mobile-friendly web page using Bootstrap 5.3 via CDN, keeping custom CSS minimal for extra polish.

## Learning Objectives
Integrate Bootstrap 5 into an existing HTML project using the official CDN.
Implement responsive layouts using Bootstrap containers, rows, columns, and gutters.
Apply Bootstrap breakpoints across mobile, tablet, and desktop screen sizes.
Build responsive information sections and academic summary cards.
Use Bootstrap typography, color, spacing, display, and alignment utilities.
Test website responsiveness using Browser Developer Tools.
Document, commit, and push completed source code to GitHub.


## Technologies Used
HTML5
CSS3 (minimal custom overrides in style.css)
Bootstrap 5.3 (CDN)
Visual Studio Code
Git & GitHub
Web Browser & Developer Tools


## Bootstrap Components & Utilities Implemented
Layout & Grid: container, row, col-12, col-sm-6, col-md-3, col-md-6, col-md-9, col-lg-3, g-3, g-4
Components: card, card-body, btn, btn-light, btn-outline-light, table-responsive, list-group, badge
Typography: fw-bold, fw-semibold, fs-2, fs-4, fs-6, small, text-start, text-center
Colors: bg-primary, bg-light, bg-dark, text-primary, text-dark, text-white, text-white-50, text-muted
Spacing & Display: d-flex, flex-column, flex-md-row, flex-wrap, justify-content-between, align-items-center, align-items-md-center, gap-2, gap-3, p-3, p-4, py-4, pb-5, mb-0, mb-1, mb-3, mb-4
Other Utilities: img-fluid, rounded, shadow-sm, border, border-0


## Responsive Design Features
Header & Navigation: Stacks vertically on mobile and aligns horizontally on medium (md) screens and up using flex-column flex-md-row.
Student Profile Section: Profile avatar stacks above student details on mobile and sits side-by-side (col-md-3 and col-md-9) on tablet/desktop.
Academic Summary Cards: Rearranges from 1 card per row on mobile (col-12), to 2 cards per row on tablet (col-md-6), to 4 cards per row on desktop (col-lg-3).
**Custom CSS (style.css):** Adds smooth scrolling (scroll-behavior: smooth), anchor scroll margins, and a subtle card hover lift animation without overriding Bootstrap's grid.


## Responsive Testing Screenshots
Mobile (375px): screenshots/mobile-375.png
Tablet (768px): screenshots/tablet-768.png
Desktop (1440px): screenshots/desktop-1440.png


## Learning Reflection
Integrating Bootstrap 5 made it much easier to organize the Student Academic Dashboard into a responsive layout without writing lengthy media queries. Using Bootstrap's grid classes, spacing utilities, and prebuilt card and button components significantly improved the visual hierarchy and consistency compared to my Week 1 HTML and CSS version. Keeping style.css focused only on small enhancements like smooth scrolling and subtle hover effects kept the code clean and maintainable. Overall, this activity showed me how a CSS framework can speed up development while ensuring the page remains readable across mobile, tablet, and desktop screens.

Quick heads-up on the HTML you pasted:
Notice that your snippet cut off right inside <div class="col-12 col-md-6 col-lg-3"> and had your style.css rules pasted directly inside index.html. Make sure those two files are separated before you commit:
 * index.html should contain only your HTML with the closing </div>, </section>, </main>, <footer>, <script>, </body>, and </html> tags.
 * style.css should contain only the html { ... }, section[id] { ... }, and .card { ... } rules.