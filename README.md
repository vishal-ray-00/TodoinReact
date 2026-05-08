# Todo Context Local App

A React todo application built with Vite, Tailwind CSS, and the React Context API. This project demonstrates a simple todo manager with persistent storage using `localStorage`, editable todo items, and state shared across components via context.

## What I built

- A responsive todo manager interface using React and Tailwind CSS.
- A context-based state management layer using `TodoContext` and `useTodo`.
- Persistent todos saved in the browser using `localStorage`.
- A form to add new todos and inputs to edit existing todos.
- Todo actions including add, edit, delete, and toggle complete status.

## Project structure

- `src/App.jsx`
  - The main application component.
  - Maintains the `todos` state and defines all todo operations.
  - Loads saved todos from `localStorage` on mount.
  - Saves the current todo list back to `localStorage` on any change.
  - Wraps the app with `TodoProvider` so child components can access todo actions.

- `src/Contexts/TodoContext.js`
  - Defines `TodoContext` and the context default value.
  - Exports `TodoProvider` and `useTodo` for easy context access.

- `src/Components/TodoForm.jsx`
  - Contains the input form for adding new todos.
  - Uses a controlled input with React state.
  - Calls `addTodo` from context to add items to the list.

- `src/Components/TodoItem.jsx`
  - Renders each todo item with edit, delete, and complete toggle controls.
  - Uses local state to switch between read-only and editable modes.
  - Calls context functions `updateTodo`, `deleteTodo`, and `toggleComplete`.

## Features

- Add a new todo
- Edit an existing todo message
- Delete a todo item
- Mark a todo as completed/uncompleted
- Persist todos between page reloads using `localStorage`
- Controlled input fields for stable React form behavior

## How it works

1. `App.jsx` holds the todo list in state.
2. When the app mounts, it reads saved todos from `localStorage`.
3. If saved todos exist, it loads them into state.
4. Any change to the todo list triggers `localStorage` update.
5. `TodoContext` makes todo state and actions available anywhere below the provider.
6. `TodoForm` uses `addTodo` to create new items.
7. `TodoItem` calls update/delete/toggle actions for each todo.

## Tech stack

- React 19
- Vite
- Tailwind CSS
- React Context API
- Browser `localStorage`

## Setup and run

```bash
cd "d:/FULL Stack/React JS/10todoContextLocal"
npm install
npm run dev
```

Open the local Vite URL shown in the terminal to use the app.

## Notes

- The app uses `useEffect` to sync todos with `localStorage`.
- The todo input is initialized as an empty string to prevent uncontrolled/controlled warnings.
- The context provider pattern keeps todo actions centralized and easy to reuse.

## Improvements I could add later

- Add a confirmation dialog before deleting a todo.
- Add filters for active/completed todos.
- Add a clear-all button.
- Add animations or better mobile styling.
