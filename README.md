# Focus — Task Manager 📋

A clean, feature-rich task manager built with pure HTML, CSS, and JavaScript. No frameworks, no build tools — just a single file you can open anywhere.

🔗 **Live Demo:** `https://<your-username>.github.io/<repo-name>/`

---

## Screenshot

> *(Add a screenshot of your app here)*

---

## Features

- ✅ **Add, complete & delete tasks** — click the checkbox to mark done, ✕ to remove
- ✏️ **Edit tasks in place** — click the ✎ button or press `E` to rename any task
- 📅 **Due dates** — assign a due date; overdue tasks show a ⚠ warning
- 🔴 **Priorities** — tag tasks as High, Medium, or Low with color-coded badges
- 📝 **Subtasks / checklists** — expand any task to add and track subtasks
- ↕️ **Drag to reorder** — grab the ⠿ handle to rearrange tasks manually
- 🔍 **Filter & sort** — filter by All / Active / Done; sort by priority, due date, or A→Z
- 💾 **Persistent storage** — tasks are saved to `localStorage` and survive page refreshes
- ⌨️ **Full keyboard accessibility** — `Space`/`Enter` on checkboxes, `E` to edit, `Delete` to remove

---

## Tech Stack

| Layer | Choice |
|-------|--------|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, CSS Grid/Flexbox, `@keyframes`) |
| Logic | Vanilla JavaScript (ES6+) |
| Storage | `localStorage` |
| Fonts | Playfair Display + IBM Plex Mono + IBM Plex Sans (Google Fonts) |
| Deployment | GitHub Pages |

---

## Getting Started

### Option 1 — Open directly
Download `index.html` and open it in any browser. No server needed.

### Option 2 — Clone & serve locally
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
# Open index.html in your browser, or serve with:
npx serve .
```

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Add new task (in input field) |
| `E` | Edit focused task |
| `Delete` / `Backspace` | Delete focused task |
| `Space` / `Enter` | Toggle checkbox |

---

## Project Structure

```
/
└── index.html    # Entire app — markup, styles, and logic in one file
└── README.md
```

---

## Deploying to GitHub Pages

1. Push `index.html` to a public GitHub repository
2. Go to **Settings → Pages**
3. Set source to **Deploy from branch → main → / (root)**
4. Your app will be live at `https://<username>.github.io/<repo>/`

---

## License

MIT — free to use, modify, and distribute.
