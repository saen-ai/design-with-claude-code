# To-Do App — Design Spec

**Date:** 2026-04-29
**Purpose:** Static HTML/CSS mockup of a simple to-do list app, used to demonstrate designing an app with Claude Code.

## Goals

- Three core screens of a to-do list app, rendered as standalone HTML files.
- A `main.html` preview page that displays all screens stacked vertically so the full app can be reviewed in a single Chrome tab.
- A clean, minimal visual style.
- Quick to build — no JS framework, no build step, no dependencies.

## Non-Goals

- Working data layer (no real task creation, persistence, or routing).
- JavaScript-driven interactivity beyond CSS hover/checked states.
- Authentication, accounts, settings, or onboarding screens.
- Responsive desktop layouts — screens are designed at mobile width only.

## File Structure

```
design with claude code/
├── main.html              # Preview page — loads all screens via iframe
├── shared/
│   └── styles.css         # Design system + component styles, shared by all screens
└── screens/
    ├── home.html          # Task list view
    ├── add-task.html      # Add new task form
    └── task-detail.html   # Single task view/edit
```

Each screen HTML file is self-contained: it links to `../shared/styles.css` and renders correctly when opened directly in a browser.

## Visual Language

- **Background:** white (`#ffffff`)
- **Surface / cards:** white with soft grey divider lines (`#e5e5e5`)
- **Text:** near-black primary (`#111111`), muted grey for secondary (`#6b6b6b`)
- **Accent:** single charcoal/black accent for checkmarks and primary buttons
- **Typography:** system font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`)
- **Spacing scale:** multiples of 8px (8, 16, 24, 32)
- **Border radius:** 12px on buttons and cards, 6px on inputs
- **Shadows:** very subtle (`0 1px 2px rgba(0,0,0,0.04)`) — used sparingly

## Mobile Frame

Each screen renders inside a 375px-wide container with:
- Rounded corners (24px)
- A faint border / subtle shadow to evoke a phone-app frame
- Full-height layout with header pinned to top, content scrolling beneath

## Screens

### home.html — Task list

- Header: "Today" (large, bold) + small muted date underneath
- List of 5–6 sample tasks, each row containing:
  - Round checkbox (left)
  - Task title
  - Optional muted secondary line (e.g., "2pm" or short note)
  - Two of the tasks shown in checked state (strikethrough, muted)
- Floating circular "+" button bottom-right for adding tasks (links to `add-task.html`)

### add-task.html — Add new task

- Header: back arrow (left) + "New Task" title (centred)
- Body:
  - Single-line title input (placeholder: "What do you need to do?")
  - Multi-line notes input (placeholder: "Notes (optional)")
- Footer: full-width "Add Task" primary button

### task-detail.html — Task detail

- Header: back arrow (left) + "Task" title (centred)
- Body:
  - Task title (editable text, large)
  - Notes (editable, multi-line)
  - Completion toggle row ("Completed" label + toggle)
- Footer: text-only "Delete task" button (muted red)

## main.html — Preview Page

- Light grey page background to make screen frames pop
- Page heading: "To-Do App — Screens"
- Each screen displayed in a vertical stack:
  - Label above (e.g., "Home", "Add Task", "Task Detail")
  - 375px-wide × ~700px-tall iframe loading the corresponding screen file
  - Generous spacing between each
- Stack is centred horizontally on the page

Using iframes means each screen file is rendered exactly as it would appear standalone, and editing a single screen reflects in the preview without changes to `main.html`.

## Interactivity

CSS-only, no JavaScript:
- Checkbox `:checked` state shows checkmark + strikethrough
- Buttons have `:hover` and `:active` states
- Inputs have `:focus` state with subtle border colour change

## Success Criteria

- Opening `main.html` in Chrome shows all three screens stacked, each labelled, each rendering inside a phone-shaped frame.
- Opening any individual screen in `screens/` directly also renders correctly with full styling.
- All screens visually consistent — same typography, spacing, colour palette.
- Total file count is 5 (1 main + 1 CSS + 3 screens). No build step, no dependencies.
