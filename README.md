# 🗂️ Smart Task Manager

A feature-rich, production-ready task management web application with a modern glassmorphism UI, built using a multi-agent workflow.

![Smart Task Manager](assets/favicon.svg)

## ✨ Features

### Core
- **Add Tasks** — Create tasks with title, priority level, and optional due date
- **Complete/Reopen Tasks** — Toggle task completion status
- **Delete Tasks** — Remove tasks with smooth exit animation
- **Task Counter** — Live count of pending, completed, and total tasks
- **localStorage Persistence** — Tasks survive page refresh and browser restart

### Bonus
- 🔍 **Real-time Search** — Filter tasks by title with debounced search
- 🎯 **Priority Levels** — High (red), Medium (amber), Low (green) with colour-coded badges
- 🌙 **Dark/Light Mode** — Toggle with system preference detection
- 📅 **Due Dates** — Date picker with overdue highlighting
- 🏷️ **Filters** — Filter by status (All/Pending/Completed) and priority (All/High/Medium/Low)

## 🏗️ Architecture

```
smart-task-manager/
├── index.html           # Semantic HTML5 structure
├── css/
│   └── styles.css       # Design system, themes, animations, responsive
├── js/
│   ├── taskManager.js   # Pure data layer — CRUD, localStorage, validation
│   ├── ui.js            # DOM rendering, events, themes, toasts
│   └── app.js           # Application entry point
├── assets/
│   └── favicon.svg      # App favicon
└── README.md            # This file
```

### Separation of Concerns

| Layer | File | Responsibility |
|-------|------|---------------|
| **Data** | `taskManager.js` | Task CRUD, validation, filtering, localStorage |
| **View** | `ui.js` | DOM rendering, event handling, theme, notifications |
| **Entry** | `app.js` | Wires data + view layers together |
| **Structure** | `index.html` | Semantic markup, accessibility |
| **Style** | `styles.css` | Design system, responsive layout, animations |

## 🚀 Getting Started

1. **Clone or download** this project
2. **Open** `index.html` in any modern browser
3. That's it! No build tools, no dependencies, no server required.

### Development Server (optional)
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using VS Code
# Install "Live Server" extension and click "Go Live"
```

## 🎨 Design System

- **Font**: [Inter](https://fonts.google.com/specimen/Inter) (Google Fonts)
- **Colors**: HSL-based CSS custom properties for easy theming
- **Effects**: Glassmorphism (backdrop-filter blur), gradient accents, micro-animations
- **Layout**: CSS Grid + Flexbox, mobile-first responsive
- **Breakpoints**: 480px (mobile) → 768px (tablet) → 1024px+ (desktop)

## 🤖 Multi-Agent Workflow

This project was built by 4 specialised agents working in parallel:

1. **Planning Agent** — Defined architecture, data model, design system, and development roadmap
2. **Frontend Agent** — Built HTML structure and CSS styling with premium glassmorphism design
3. **Backend Logic Agent** — Implemented TaskManager class with CRUD, validation, and localStorage
4. **Integration Agent** — Created UIManager for DOM rendering, event handling, and wired everything together

## 📱 Browser Support

- Chrome 80+
- Firefox 80+
- Safari 14+
- Edge 80+

## 📄 License

MIT License — free to use, modify, and distribute.
