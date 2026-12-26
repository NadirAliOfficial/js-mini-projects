# My Projects

A collection of frontend web experiments, UI components, and mini-projects built with vanilla JavaScript and React.

## Projects

| Folder | Description |
|--------|-------------|
| `todo-app/` | Todo list with local storage persistence |
| `weather-widget/` | Weather widget using OpenWeatherMap API |
| `calculator/` | Scientific calculator with keyboard support |
| `quiz-app/` | Multiple choice quiz with score tracking |
| `countdown-timer/` | Customizable countdown with sound alerts |

## Setup

```bash
git clone https://github.com/NadirAliOfficial/myproject
cd myproject
npm install
npm start
```

Or just open any `index.html` directly in a browser for the vanilla JS projects.

## Tech Stack

- HTML5, CSS3, JavaScript (ES6+)
- React (for component-based projects)
- LocalStorage API
- Public REST APIs (OpenWeatherMap, etc.)

## Description

This repository contains a set of small, self‑contained front‑end demos. Each demo lives in its own folder and can be run either by opening the provided `index.html` in a browser (for the vanilla JavaScript examples) or by using the Vite development server for the React‑based projects.

## Features

- **Todo App** – Add, complete, and delete tasks with persistence via `localStorage`.
- **Weather Widget** – Fetch current weather data from the OpenWeatherMap API and display it.
- **Calculator** – Full‑screen scientific calculator supporting keyboard input and basic operations.
- **Quiz App** – Multiple‑choice quiz with immediate feedback and score tracking.
- **Countdown Timer** – Configurable timer with sound alerts when the countdown finishes.

## Requirements

- Node.js (any recent LTS version)
- npm (comes with Node.js)

## Installation

```bash
npm install            # installs all dependencies listed in package.json
```

The vanilla JavaScript projects have no additional dependencies.

## Configuration

No environment variables are required for the current projects.

## Usage

- **React projects (Todo App, Weather Widget, Quiz App)**: start the Vite dev server
  ```bash
  npm run dev
  ```
  Then open the URL shown in the terminal (usually `http://localhost:5173`).
- **Vanilla JavaScript projects (Calculator, Countdown Timer)**: simply open the corresponding `index.html` file in a web browser, e.g.
  ```bash
  open calculator/index.html
  ```

## Project Structure

```
.gitignore
LICENSE
README.md
package.json
postcss.config.js
tailwind.config.js
vite.config.js
index.html
calculator/
  app.js
  index.html
  style.css
countdown-timer/
  app.js
  index.html
  style.css
quiz-app/
  app.js
  index.html
  style.css
todo-app/
  app.js
  index.html
  style.css
weather-widget/
  app.js
  index.html
  style.css
```

## License

MIT
