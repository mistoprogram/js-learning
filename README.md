# js-learning-journey

A structured, session-by-session JavaScript course built for two — taught live, project-driven, and version-controlled from day one.

---

## What this is

This repo is a shared learning space. Each phase introduces one core concept through a real mini-project. By the end, a fully functional todo app built from scratch — no frameworks, no shortcuts.

**Teacher:** Venven  
**Student:** Misha  
**Format:** Sync sessions, 75–90 min each, pair programming  
**Total sessions:** 8 across 4 phases

---

## How the repo is structured

```
js-learning-journey/
├── README.md
├── phase-1-logic-and-functions/
│   ├── starter/
│   │   └── inventory-analyzer.js   ← Misha works here
│   └── solution/
│       └── inventory-analyzer.js   ← reviewed after session
├── phase-2-the-dom/
│   ├── starter/
│   │   ├── index.html
│   │   ├── style.css
│   │   └── dom-builder.js
│   └── solution/
│       └── dom-builder.js
├── phase-3-events/
│   ├── starter/
│   │   ├── index.html
│   │   ├── style.css
│   │   └── word-counter.js
│   └── solution/
│       └── word-counter.js
└── phase-4-final-project/
    ├── starter/
    │   ├── index.html
    │   ├── style.css
    │   └── todo-app.js
    └── solution/
        └── todo-app.js
```

Every phase has a `starter/` folder with TODOs and hints pre-written, and a `solution/` folder that stays closed until after the session.

---

## Phases

### Phase 1 — Logic & Functions
**Sessions 1–2 · Project: `inventory-analyzer.js`**

Core JS before touching the browser. Variables, types, control flow, arrays, and functions. The inventory analyzer reads a list of products and computes totals, filters low stock, and formats output — all with pure logic, no DOM.

Key concepts: `let` / `const`, `if/else`, `for` loops, array of objects, function declaration, parameters, return values, `filter`, `map`

---

### Phase 2 — The DOM
**Sessions 3–4 · Project: `dom-builder.js`**

First contact with the browser. Learning to read and write to the page using JavaScript. The dom-builder takes an array of items and dynamically renders them as HTML — no hardcoding in the HTML file.

Key concepts: `querySelector`, `getElementById`, `innerHTML`, `createElement`, `appendChild`, `remove`, `classList`

---

### Phase 3 — Events
**Sessions 5–6 · Project: `word-counter.js`**

Making pages respond to user input. The word counter tracks typing in real time, displays word and character counts, and highlights when a limit is exceeded. First real integration of DOM + events together.

Key concepts: `addEventListener`, `event.target`, `input` event, `keydown`, `classList.toggle`, `split`, string methods

---

### Phase 4 — Final Project
**Sessions 7–8 · Project: `todo-app.js`**

Everything combined. Misha designs the HTML structure herself, then builds add, delete, toggle complete, filter by status, and localStorage persistence. Teacher role shifts to reviewer — she leads.

Key concepts: full DOM manipulation, event handling, `localStorage`, `JSON.stringify` / `JSON.parse`, filter logic, app state management

---

## Ground rules

**For Misha**
- Work in `starter/` files only during sessions
- Read the TODO comments before each session — understanding the shape of the problem is half the work
- Don't look at `solution/` until after the session ends
- Commit your work at the end of every session, even if incomplete — progress is progress
- Errors are not failures. Read them out loud before asking for help

**For sessions**
- No skipping phases — each one is a prerequisite for the next
- No Googling during the exercise portion — figure it out first, research after
- If stuck for more than 5 minutes, ask one specific question — not "I don't get it"

---

## Session log

| Session | Phase | Topic | Status |
|---------|-------|-------|--------|
| 1 | Phase 1 | Variables, types & control flow | — |
| 2 | Phase 1 | Functions & inventory-analyzer.js | — |
| 3 | Phase 2 | DOM selectors & reading the page | — |
| 4 | Phase 2 | Creating & removing elements | — |
| 5 | Phase 3 | addEventListener & the event object | — |
| 6 | Phase 3 | Build word-counter.js | — |
| 7 | Phase 4 | Plan & scaffold the todo app | — |
| 8 | Phase 4 | Complete, polish & ship | — |

Update status to `done` after each session. Add notes if needed.

---

## Tools

| Tool | Why |
|------|-----|
| VS Code | Writing and editing files |
| Live Server (VS Code extension) | Auto-refresh browser on save |
| Chrome DevTools Console | Live JS sandbox during sessions |
| Git + GitHub | Version control and progress tracking |
| Node.js (optional) | Run `.js` files from terminal |

---

## Resources

**DOM**
- [freeCodeCamp DOM Manipulation Handbook](https://www.freecodecamp.org/news/dom-manipulation-hardest-parts/) — start here
- [MDN DOM Scripting Guide](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction)

**Events**
- [MDN Introduction to Events](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Events)
- [MDN addEventListener reference](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
- [MDN Events Practice Tasks](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Test_your_skills:_Events)

**General reference**
- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) — bookmark this

---

*Built session by session. Committed line by line.*