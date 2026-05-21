# 📝 Keeper App

> A Google Keep-inspired note-taking app built with **React** and **Material UI**.

![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=flat&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?style=flat&logo=vite&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-5.x-007FFF?style=flat&logo=mui&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

---

## 📌 About

**Keeper App** is a lightweight, responsive note-taking web application inspired by Google Keep. Built as part of Angela Yu's **100 Days of Code: Web Development Bootcamp**, this project (Part 3) demonstrates core React concepts including state management, component composition, and handling user interactions.

---

## ✨ Features

### 🖊️ Create Notes
- Click on the input area to **expand** the note creation form
- Enter a **Title** and **Content** for each note
- Hit the **floating yellow ➕ button** to add the note instantly
- Empty notes are blocked from being submitted

### 🗑️ Delete Notes
- Every note card has a **delete (🗑️) icon button**
- Clicking it instantly removes the note from the list
- Powered by React's `filter` function for clean state updates

### 🎞️ Expand Animation
- The create area starts as a **single-line input**
- On click, it **smoothly expands** to reveal the Title field and Add button
- Uses Material UI's `Zoom` transition for a polished feel

### 🏷️ Note Cards
- Notes are displayed as **floating cards** in a Pinterest-style grid layout
- Cards support **multi-line content** with proper word wrapping
- Smooth **hover shadow** effect for a tactile feel

### 🎨 Google Keep-Inspired UI
- **Yellow header** with a Highlight icon and stylized "Keeper" font
- Clean white cards with subtle box shadows
- Responsive form centered on the page
- Google Fonts: **McLaren** (headings) + **Montserrat** (body)

### 📅 Dynamic Footer
- Displays the **current year** automatically using JavaScript's `Date` object

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **React 18** | UI library & component architecture |
| **Vite** | Lightning-fast dev server & bundler |
| **Material UI (MUI) v5** | Icons, Fab button, Zoom animation |
| **CSS3** | Custom styles, layout, hover effects |
| **Google Fonts** | McLaren & Montserrat typography |

---

## 📁 Project Structure

```
keeper-app/
├── index.html                  # App entry HTML
├── vite.config.js              # Vite configuration
├── package.json                # Dependencies & scripts
├── public/
│   └── styles.css              # Global styles
└── src/
    ├── index.jsx               # React root (createRoot)
    └── components/
        ├── App.jsx             # Root component, state management
        ├── Header.jsx          # Top navigation bar
        ├── Footer.jsx          # Copyright footer
        ├── CreateArea.jsx      # Note input form with expand effect
        └── Note.jsx            # Individual note card
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v16 or higher)
- npm (comes with Node.js)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/keeper-app.git

# 2. Navigate into the project folder
cd keeper-app

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

Then open your browser and visit: **http://localhost:5173**

### Build for Production

```bash
npm run build
npm run preview
```

---

## 🧠 React Concepts Used

- **`useState` Hook** — tracks the notes array and form expansion state
- **Controlled Components** — form inputs sync with React state via `onChange`
- **Props & Callbacks** — child components communicate with parent via props
- **Array Methods** — `map` to render notes, `filter` to delete them
- **Conditional Rendering** — Title input and Add button only appear when expanded
- **`createRoot` API** — modern React 18 rendering method

---

## 📸 App Preview

```
┌──────────────────────────────────┐
│  💡 Keeper                       │  ← Yellow header
├──────────────────────────────────┤
│                                  │
│  ┌────────────────────────────┐  │
│  │ Take a note...          ➕ │  │  ← Collapsed form
│  └────────────────────────────┘  │
│                                  │
│  ┌──────────┐  ┌──────────┐     │
│  │ Title    │  │ Title    │     │  ← Note cards
│  │          │  │          │     │
│  │ Content  │  │ Content  │     │
│  │       🗑️ │  │       🗑️ │     │
│  └──────────┘  └──────────┘     │
│                                  │
│         Copyright © 2025         │  ← Dynamic footer
└──────────────────────────────────┘
```

---

## 🤝 Contributing

Pull requests are welcome! Feel free to open an issue for bugs or feature suggestions.

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

---

> Built with ❤️ as part of [Angela Yu's Web Dev Bootcamp](https://www.udemy.com/course/the-complete-web-development-bootcamp/)
