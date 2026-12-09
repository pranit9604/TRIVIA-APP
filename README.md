<p align="center">
  <img src="docs/banner.png" alt="Trivia Fun Facts – instant trivia for any number, date or math fact" width="100%" />
</p>

<h1 align="center">🎲 Trivia Fun Facts App</h1>

<p align="center">
  A responsive, interactive trivia app built with <b>React</b> and powered by the <a href="http://numbersapi.com/">Numbers API</a>.<br/>
  Type a number, a date or a math number and get a fun fact instantly.
</p>

<p align="center">
  <a href="https://scintillating-tanuki-5165f7.netlify.app/"><img src="https://img.shields.io/badge/Live_Demo-Netlify-00C7B7?logo=netlify&logoColor=white" alt="Live demo" /></a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Tests-Jest_%2B_RTL-C21325?logo=jest&logoColor=white" alt="Jest" />
</p>

---

## 🌐 Live Demo

**👉 [scintillating-tanuki-5165f7.netlify.app](https://scintillating-tanuki-5165f7.netlify.app/)**

## ✨ Features

### Core
- **Three inputs** – general number, date and math number (`NumberInput`, `DateInput`, `MathInput`)
- **Instant trivia** – results appear as you type, debounced with `lodash.debounce` to avoid extra API calls
- **Input validation** – clear, animated error messages for invalid values
- **Responsive UI** – works on mobile, tablet and desktop

### Extras
- ⭐ **Favorites** – save any fact with one click; stored in `localStorage` so it survives reloads
- 🔔 **Badge counter** on a floating favorites button
- 🔍 **Filter favorites** by category: General, Math or Date
- 🏷️ **Icons and labels** for each fact type
- ✨ **Glassmorphism cards**, smooth transitions and hover effects
- 🧘 Friendly **empty and error states**
- ✅ **Unit tests** for every core component

## 📸 Screenshots

| Input screen | Live trivia response |
| --- | --- |
| ![Initial input screen](https://github.com/user-attachments/assets/b54da340-95c0-4013-a1b1-b1900c459417) | ![Live trivia response](https://github.com/user-attachments/assets/0077513f-c23d-4dda-b305-9c01b5a33e02) |

| Focused trivia card | Scrollable trivia feed |
| --- | --- |
| ![Focused trivia highlight](https://github.com/user-attachments/assets/ccf6ac63-6166-431f-a5b3-f8fa0b989928) | ![Scrollable trivia feed](https://github.com/user-attachments/assets/f2002eeb-56c9-4871-9d4a-af2739f00a87) |

| Floating favorites button | Favorites panel |
| --- | --- |
| ![Floating favorites button](https://github.com/user-attachments/assets/b46a5356-6787-4cc9-a836-a7886a075d65) | ![Favorites panel](https://github.com/user-attachments/assets/c947d38e-07f2-4727-bca8-4c673c25d803) |

| Filtered view – Math | Filtered view – empty state |
| --- | --- |
| ![Filtered math trivia](https://github.com/user-attachments/assets/90e4c530-3df6-4211-b6b2-9cd5d22952f2) | ![Empty state](https://github.com/user-attachments/assets/6fedffd1-f9a5-4e4e-95b7-5c9408bcfe30) |

<p align="center">
  <b>Input validation with error feedback</b><br/>
  <img src="https://github.com/user-attachments/assets/8eb7a2ec-7bb6-44c5-8588-7dc12a4526db" alt="Input validation" width="70%" />
</p>

## 🛠️ Tech Stack

| Area              | Technology                                  |
| ----------------- | ------------------------------------------- |
| Framework         | React 19 (JavaScript), Create React App     |
| Styling           | Plain CSS with responsive layouts           |
| Data              | [Numbers API](http://numbersapi.com/)       |
| State             | React `useState` / `useEffect` hooks        |
| Utilities         | `lodash.debounce`, `react-icons`            |
| Persistence       | `localStorage` (favorites)                  |
| Testing           | Jest + React Testing Library                |
| Hosting           | Netlify                                     |

## 📂 Project Structure

```
TRIVIA-APP/
└── frontend/
    ├── public/
    └── src/
        ├── App.js
        ├── index.js
        ├── components/
        │   ├── NumberInput.js   (+ .test.js)
        │   ├── DateInput.js     (+ .test.js)
        │   ├── MathInput.js     (+ .test.js)
        │   ├── TriviaCard.js    (+ .test.js)
        │   └── TriviaPanel.js   (+ .test.js)
        └── styles/
            ├── App.css
            ├── NumberInput.css
            ├── DateInput.css
            ├── MathInput.css
            ├── TriviaCard.css
            └── TriviaPanel.css
```

## 🚀 Getting Started

**Prerequisites:** Node.js 18 or newer and npm.

```bash
# 1. Clone the repository
git clone https://github.com/pranit9604/TRIVIA-APP.git
cd TRIVIA-APP/frontend

# 2. Install dependencies
npm install

# 3. Start the app
npm start
```

Open **http://localhost:3000** in your browser.

### Available scripts

| Command         | What it does                         |
| --------------- | ------------------------------------ |
| `npm start`     | Run the app in development mode      |
| `npm test`      | Run the unit tests in watch mode     |
| `npm run build` | Build the app for production         |

## ✅ Assignment Requirements

| Requirement            | How it's met                                              |
| ---------------------- | --------------------------------------------------------- |
| Three inputs           | `NumberInput`, `DateInput`, `MathInput` components        |
| Show trivia instantly  | Debounced inputs feed `TriviaPanel`, which renders cards |
| Input validation       | Per-input validation with user-friendly error messages    |
| Responsive UI          | Responsive CSS for mobile, tablet and desktop             |

## 👤 Author

**Pranit Kakan** – [@pranit9604](https://github.com/pranit9604)

If you like this project, please give it a ⭐!
