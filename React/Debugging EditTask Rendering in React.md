# Debugging EditTask Rendering in React

While developing the Task section of FocusYar, I encountered an issue where `EditTask` didn't appear after clicking the Edit button.

### What I checked

**1. Todo vs Todo[]**

```ts
Todo
```

represents a single task.

```ts
Todo[]
```

represents an array of tasks.

When using `find()`:

```ts
const selectedTodo = todos.find(
  (todo) => todo.id === selectedId
);
```

the result is a single Todo or `undefined`.

---

**2. MouseEvent type**

The click handler was attached to a button, so the correct event type was:

```ts
React.MouseEvent<HTMLButtonElement>
```

not:

```ts
React.MouseEvent<HTMLDivElement>
```

---

**3. Render condition**

The component was rendered conditionally:

```tsx
{openDetailTsk === detail.id && afterEditDetailTask && (
  <EditTask />
)}
```

Both conditions needed to be true.

I was updating `openDetailTsk`, but `afterEditDetailTask` remained `false`.

After tracing the state changes, I found the actual problem.

### Key takeaway

When a React component doesn't appear, check the chain:

```text
Event
  ↓
State update
  ↓
Render condition
  ↓
Component
```

Don't immediately assume the component itself is broken.

This debugging process helped me better understand React state, conditional rendering, DOM event types, and TypeScript.
