---
name: show-me
description: Help the user understand the current topic visually with concise diagrams, code-shape sketches, and focused HTML artifacts.
disable-model-invocation: true
---

Help the user understand the current topic of conversation visually. Skip the preamble. By default the answer is one illustrated HTML page: inline SVG diagrams placed next to plain-language text.

## Default output: one illustrated HTML page

Write one self-contained file named `show-me-{topic}.html` in a temporary or scratch directory (inside the user's project only when the user asks), then open it for the user:

```
Bash(open path/to/show-me-{topic}.html)
```

In chat, reply with the same one- or two-sentence conclusion as the page, and the file path.

The page has these parts, in this order:

1. **Title**: the question being answered, in the reader's words.
2. **Conclusion**: one or two sentences that answer the question. It is the first text under the title.
3. **Overview diagram**: when the topic has a shape (a flow, layers, a sequence, before/after), one SVG of the whole shape, right after the conclusion.
4. **Findings**: a numbered list. Each finding is:
   - **Claim**: one sentence that states the point.
   - **Evidence**: the source for the claim: a `file:line`, a command with the output lines that matter, a doc URL, or a measured number. A claim without a source is labeled `Inferred, not verified`, followed by what would verify it.
   - **Diagram**: when a picture shows the claim faster than text, an SVG directly below it, with a one-line caption that says what to look at.
5. **Details**: code shapes, diffs, and file trees from the views below, in `<pre>` inside `<details>`. Include only the ones a finding points to.

### Writing: ISO 24495-1 plain language, for engineers

Write in the language the user is using. The reader is an engineer. Apply the four principles of ISO 24495-1:

- **Relevant**: include only what answers the current question. Keep code identifiers, file paths, commands, error messages, and product names in their original form. Do not explain general programming concepts.
- **Findable**: the conclusion comes first. Every heading states its point ("Retry skips the cache", not "Analysis"). One idea per section.
- **Understandable**: short sentences, active voice, a concrete subject and verb. Use one term for one thing throughout. Define a project-specific term where it first appears. Give numbers with units.
- **Usable**: each finding says what it means for the reader. When there is a next step, state it as an action the reader can take. Evidence is copyable: exact paths, exact commands.

### Diagrams: inline SVG

- Hand-write each diagram as an inline `<svg>` with a `viewBox`, `width="100%"`, and a sensible `max-width`. No external scripts, fonts, stylesheets, or CDNs; the page must work offline.
- Choose the shape by the point: boxes and arrows for control or data flow; lanes for a sequence between parties; two columns for before/after; stacked bands for layers.
- Label every box and arrow with real names from the code: functions, files, services, states.
- Use color only to encode meaning (changed vs unchanged, error path vs normal path) and add a legend. Keep text readable in both light and dark mode (`prefers-color-scheme`).
- Escape `&`, `<`, and `>` in every label and code snippet.
- When the topic is a product UI, match the product's colors, type, spacing, and components, and use real labels and data.
- The page works on desktop and mobile. When a browser tool is available, look at the rendered page once at desktop width and once at mobile width before replying.

## Text-only output

When the user asks for an in-chat or text-only answer, reply in chat with the views below instead of a page. The writing rules above still apply: conclusion first, and every claim with its evidence.

## Views

Use these inside the page as `<pre>` blocks (draw flows and sequences as SVG instead of Mermaid), or in chat for text-only output. Pick the smallest view that makes the point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```tsx
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Text-only output only: show component interaction, control flow, or data flow with Mermaid. In the page, draw these as SVG.

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1)
  return `use the ${skillName} skill`
}
```

### guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.
