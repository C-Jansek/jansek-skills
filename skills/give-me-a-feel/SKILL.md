---
name: give-me-a-feel
description: Use when the user needs a compact visual explanation of a code change; choose a useful diagram, tree, pseudocode sketch, or diff.
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

Help the user quickly understand what changed. Choose the smallest visual representation that exposes the relevant behavior, structure, or ownership. Keep it next to the short explanation it supports; omit irrelevant detail.

## Choose a representation

- **Pseudocode** for a changed algorithm or decision flow.
- **Call tree** for runtime control flow or delegation.
- **Component tree** for UI structure, including important state and module boundaries.
- **Shallow file tree** for responsibility changes or a broad refactor.
- **Mermaid** for component interaction, control flow, or data flow.
- **Focused diff** when the point is what changed and the surrounding shape already exists.
- **Whole code block** when most of it is new, omitted context would hide ownership or order, or the user needs a copyable target shape.

Match the view to the change:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

```text
saveForm
  createItem
    persistDraft
    launchJob
  navigateToItem
```

```text
<ItemPage>
  useItemEvents()
  <ItemToolbar>
    <ActionButton />
  <ItemTimeline />
```

```text
src/
├── commands/       # parses user actions
├── items/          # owns item state
└── transport/      # sends API requests
```

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Server
    User->>UI: choose command
    UI->>Server: send request
    Server-->>UI: stream result
```

```diff
 <ItemPage>
   useItemEvents()
   <ItemToolbar>
+    <ActionButton />
   <ItemTimeline>
+    <ResultCard />
```

```diff
 src/
 ├── commands/
+│   └── export.ts        # expands the slash command
 ├── items/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

```diff
 saveForm
   createItem
     persistDraft
+    expandCommand
     launchJob
-  navigateToItem
+  navigateToItem
+    subscribeToEvents
```

```ts
function expandCommand(command: string): string {
  const commandName = command.slice(1);
  return `run ${commandName}`;
}
```

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

For component, file-layout, or call-tree changes, show only the relevant additions, removals, and ownership. Show unchanged neighbors only when needed to make the change clear.
Use one representation or several only when each adds clarity; avoid overwhelming the user with redundant views.

## Boundaries

- Base the explanation on the supplied diff and verified code context. Mark uncertainty; do not invent unseen structure.
- Explain the change, not whether it is correct. Use the `code-review` skill for a review.
- Do not force a diagram when a concise diff or plain explanation is clearer.
