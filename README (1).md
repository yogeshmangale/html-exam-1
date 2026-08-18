# 🔐 Login Form — HTML & CSS Project

A clean, modern, responsive **Login Form UI** built using pure **HTML5** and **CSS3** — no JavaScript or frameworks involved. The design features a centered card layout with email/password fields, a "Forgot Password" link, social login icons, and a signup redirect.

---

## 📌 Objective

The objective of this project is to design and develop a **visually appealing, user-friendly Login Page** that demonstrates core front-end development concepts such as:

- Structuring a form using semantic HTML
- Styling UI components using CSS (Flexbox, box model, custom properties)
- Creating a card-based, centered layout that works over a background image
- Practicing good UI/UX principles like spacing, color contrast, and visual hierarchy

---

## 🧭 Program Flow

```
┌─────────────────────────────┐
│        Page Loads           │
│   (exam1.html + exam1.css)  │
└──────────────┬───────────────┘
               │
               ▼
┌─────────────────────────────┐
│  Background image loads      │
│  (bg.jpg) covers full screen │
└──────────────┬───────────────┘
               │
               ▼
┌─────────────────────────────┐
│  White "box" card is         │
│  centered on screen using    │
│  Flexbox (body)              │
└──────────────┬───────────────┘
               │
               ▼
┌─────────────────────────────┐
│  User sees:                  │
│  - Title "Login Form"        │
│  - Email input field         │
│  - Password input field      │
│  - "Forgot Password?" link   │
└──────────────┬───────────────┘
               │
               ▼
┌─────────────────────────────┐
│  User clicks "Login Now"     │
│  button (type="submit")      │
└──────────────┬───────────────┘
               │
               ▼
┌─────────────────────────────┐
│  Alternative options shown:  │
│  - "Or" divider               │
│  - Social login icons (G, f) │
│  - "Signup Now" link          │
└─────────────────────────────┘
```

**Note:** This is a **static UI-only** project. The form does not currently have JavaScript validation or backend integration — clicking "Login Now" will attempt a default HTML form submission with no action defined.

---

## ❗ Problem Statement

Design a **login interface** for a web application that:

1. Presents users with a simple, distraction-free way to enter their **email** and **password**.
2. Provides a **"Forgot Password?"** option for account recovery.
3. Offers **alternative login methods** (e.g., Google, Facebook) as quick-access icons.
4. Includes a clear **call-to-action** for new users to sign up.
5. Is **visually centered** and aesthetically styled against a full-screen background image, ensuring good readability and contrast against the background.
6. Uses only **HTML and CSS** (no external libraries/frameworks) to keep the solution lightweight and dependency-free.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5      | Page structure & form elements |
| CSS3       | Styling, layout (Flexbox), colors, spacing |

---

## 📂 File Structure

```
project/
│
├── exam1.html     # Markup for the login form
├── exam1.css      # Styling for the login form
├── bg.jpg         # Background image (referenced, must be added)
└── README.md      # Project documentation
```

---

## ⚠️ Known Issues / Improvements To Fix

- [ ] The stylesheet is linked using an **absolute local file path** (`file:///D:/htmal and css/exam1.html/exam1.css`) — this will break on any other machine. It should be changed to a **relative path**: `href="exam1.css"`.
- [ ] `<head>` is missing the `<html lang="en">` wrapper and `<meta charset="UTF-8">` / viewport meta tag — recommended for proper rendering and accessibility.
- [ ] `min-height: 60cap` in `body` uses an unusual/experimental CSS unit (`cap`) — consider using `100vh` for reliable full-height centering.
- [ ] The `.pp` class is reused for both the "Forgot Password?" link and the "Not a member?" paragraph — consider separate class names for clarity.
- [ ] No JavaScript validation for empty fields or invalid email format.
- [ ] `bg.jpg` must exist in the same directory, or the background won't display.

---

## 🚀 How To Run

1. Make sure `exam1.html`, `exam1.css`, and `bg.jpg` are in the **same folder**.
2. Fix the CSS link in `exam1.html` to:
   ```html
   <link rel="stylesheet" href="exam1.css">
   ```
3. Open `exam1.html` in any web browser.

---

## 👤 Author

**Yogesh**

---

## 📄 License

This project is created for **educational/practice purposes**.
