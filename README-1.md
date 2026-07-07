# To-Do App

A React to-do list built with `useReducer` for centralized, predictable state management.

## Features

- Add, edit, toggle, and delete tasks
- Filter by All / Active / Completed
- Clear all completed tasks at once
- Double-click a task to edit it inline

## Files

- `todo-app.jsx` — the app component (default export: `TodoApp`)

## Requirements

- React 18+
- [lucide-react](https://lucide.dev/) for icons (`npm install lucide-react`)
- Tailwind CSS configured in your project (used for all styling)

## Usage

```jsx
import TodoApp from "./todo-app";

function App() {
  return <TodoApp />;
}

export default App;
```

## State shape

```js
{
  todos: [{ id, text, completed }],
  filter: "all" | "active" | "completed"
}
```

## Actions

| Action             | Payload                | Description                     |
|---------------------|-------------------------|----------------------------------|
| `ADD_TODO`          | `string` (text)         | Adds a new task                 |
| `TOGGLE_TODO`       | `id`                    | Toggles completed state         |
| `DELETE_TODO`       | `id`                    | Removes a task                  |
| `EDIT_TODO`         | `{ id, text }`          | Updates task text               |
| `SET_FILTER`        | `"all" \| "active" \| "completed"` | Changes visible filter |
| `CLEAR_COMPLETED`   | —                        | Removes all completed tasks     |

## Notes

- State is in-memory only; refreshing the page clears tasks. To persist, sync `state.todos` to `localStorage` (or a backend) inside the reducer or via a `useEffect`.
- IDs are generated with a simple incrementing counter (`nextId`), fine for a single session — swap for `crypto.randomUUID()` if tasks need to persist across reloads.
