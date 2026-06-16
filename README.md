# Laundry Services - CSS-Only Mobile Hamburger Menu

An implementation of a functional mobile hamburger menu for the Laundry Services landing page, built entirely without JavaScript by utilizing advanced CSS selectors and pseudo-classes.

## 📝 Project Overview

Building upon the previous responsive design task, this assignment required adding a functional mobile navigation menu. The primary challenge and learning objective was to trigger the menu's visibility on click/touch using **only CSS** (strictly no JavaScript). 

This was achieved using the CSS `:focus` pseudo-class and the general sibling combinator (`~`).

## ✨ Key Features & Task Requirements Met

### Navbar & Icon Integration
- **Hidden by Default:** The hamburger menu wrapper is set to `display: none;` on desktop and tablet views.
- **Mobile Visibility:** Inside the `@media (max-width: 768px)` query, the hamburger icon becomes visible, and the standard desktop navigation links are hidden.

### Menu List (The Drawer)
- **Absolute Positioning:** The mobile menu list is implemented as a `div` with `position: absolute;`, fixed to the right side of the screen (`right: 0;`), covering 65% of the viewport width.
- **Hidden State:** It is set to `display: none;` by default in the mobile view.

### 💡 CSS-Only Click Tracking (No JavaScript)
- The hamburger icon is wrapped in a `<button>` element to natively support focus states.
- The button and the menu list are placed as **siblings** inside a parent wrapper (`.hamburger-wrapper`).
- **The Magic Rule:** `hamburger-btn:focus ~ .mobile-menu-list { display: block; }`
- When the user taps the hamburger button, it gains focus, and the CSS sibling selector immediately changes the display property of the menu list from `none` to `block`.

## 🛠️ Technologies Used

- **HTML5:** Semantic structure grouping the trigger button and menu list as siblings.
- **CSS3:** Advanced combinators (`~`) and pseudo-classes (`:focus`, `:hover`).

## 📂 File Structure

```text
📁 laundry-services-hamburger
 ├── 📄 index.html          # HTML structure containing the sibling elements
 ├── 📄 style.css           # CSS styles containing the :focus logic
 └── 📄 README.md           # Project documentation