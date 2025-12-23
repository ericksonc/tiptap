# Tiptap 2024-2025 Primer: What's New

> A guide for developers returning to Tiptap after a few years away.

## The Big Picture

If you used Tiptap around 2020-2021, here's what's changed:

1. **Tiptap 2.x became stable** - The API you remember is largely the same
2. **Tiptap 3.x launched** - Major new features, same familiar patterns
3. **First-party Markdown support** - No more community packages needed
4. **Pro extensions** - Commercial tier with AI, comments, collaboration features
5. **Stronger TypeScript** - Better types, stricter module resolution

The core philosophy remains: headless, extensible, ProseMirror-powered. What's changed is the depth of built-in features.

---

## The Headline Features

### 1. Native Markdown Support

The biggest addition. Tiptap now has official bidirectional markdown support via `@tiptap/markdown`.

**Before (community solutions):**
```typescript
// Various community packages with inconsistent APIs
import { markdownToHtml } from 'some-community-package'
const html = markdownToHtml(markdown)
new Editor({ content: html })
```

**Now (official support):**
```typescript
import { Editor } from '@tiptap/core'
import { Markdown } from '@tiptap/markdown'
import StarterKit from '@tiptap/starter-kit'

const editor = new Editor({
  extensions: [StarterKit, Markdown],
  content: '# Hello\n\nThis is **markdown**.',
  contentType: 'markdown',  // Tell the editor it's markdown
})

// Get markdown back out
const markdown = editor.getMarkdown()

// Parse markdown programmatically
const json = editor.markdown.parse('# New content')
```

All content insertion commands now accept `contentType: 'markdown'`:
```typescript
editor.commands.insertContent('**bold text**', { contentType: 'markdown' })
```

This uses [marked.js](https://marked.js.org) under the hood and is configurable.

### 2. Resizable Images (and Other Media)

Images can now be resized by dragging handles. No external package needed.

```typescript
import Image from '@tiptap/extension-image'

Image.configure({
  resize: true,  // That's it!
})
```

For custom media nodes, there's a new `ResizableNodeView` class:
```typescript
import { ResizableNodeView } from '@tiptap/core'

// Wrap any element with resize handles
new ResizableNodeView({
  element: myVideoElement,
  onCommit: (width, height) => {
    // Persist the new size
  },
  options: {
    preserveAspectRatio: true,
    min: { width: 100, height: 100 },
  }
})
```

### 3. RTL/LTR Text Direction

Native support for right-to-left languages:

```typescript
const editor = new Editor({
  textDirection: 'auto', // 'ltr', 'rtl', or 'auto'
})

// Or control per-node:
editor.commands.setTextDirection('rtl')
```

This properly handles Arabic, Hebrew, and bidirectional text mixing.

### 4. Static Rendering

Render Tiptap content to HTML without an editor instance - perfect for SSR:

```typescript
import { renderToHTMLString } from '@tiptap/static-renderer'

// Server-side: convert Tiptap JSON to HTML
const html = renderToHTMLString(tiptapJson, extensions)

// Also supports React elements and Markdown output
import { renderToReactElement, renderToMarkdown } from '@tiptap/static-renderer'
```

### 5. Collaboration Position Mapping

New primitives for tracking positions across collaborative edits:

```typescript
// Create a position that survives collaborative changes
const pos = editor.utils.createMappablePosition(42)

// Later, after Y.js syncs:
const { position } = editor.utils.getUpdatedPosition(pos, transaction)
```

This solves the common problem of cursors/selections jumping around during collaboration.

---

## Package Reorganization

### Consolidated Extensions

Several extensions have been merged:

| Old Packages | New Location |
|--------------|--------------|
| `extension-list-item`, `extension-task-item`, `extension-task-list` | `@tiptap/extension-list` |
| `extension-table-cell`, `extension-table-header`, `extension-table-row` | `@tiptap/extension-table` |
| `extension-history` | `@tiptap/extensions` (as `UndoRedo`) |
| `extension-character-count`, `extension-dropcursor`, etc. | `@tiptap/extensions` |

### New Packages

| Package | Purpose |
|---------|---------|
| `@tiptap/markdown` | Markdown parsing/serialization |
| `@tiptap/static-renderer` | Server-side rendering |
| `@tiptap/extension-twitch` | Embed Twitch streams |
| `@tiptap/extension-details` | Collapsible details/summary |

---

## API Enhancements

### Editor Options

```typescript
new Editor({
  // New options:
  contentType: 'markdown',        // Tell editor your content format
  textDirection: 'auto',          // RTL/LTR support

  // Enhanced element mounting:
  element: document.body,                    // Append to element
  element: { mount: myElement },              // Replace element entirely
  element: (editorEl) => myPortal(editorEl), // Custom mounting
  element: null,                              // Don't auto-mount
})
```

### BubbleMenu & FloatingMenu

Now support dynamic `appendTo` for positioning in modals/portals:

```typescript
BubbleMenu.configure({
  appendTo: () => document.querySelector('.editor-container'),
})

// React:
<BubbleMenu editor={editor} appendTo={() => containerRef.current}>
  <ToolbarButtons />
</BubbleMenu>
```

### Command Exports

All command types are now exported for TypeScript users:

```typescript
import { commands, type SetContentOptions } from '@tiptap/core'
```

---

## What Changed Under the Hood

### TypeScript Module Resolution

The project migrated to `nodenext` resolution. If you're extending Tiptap:
- Internal imports use `.js` extensions
- Type inference is stricter
- Better ESM/CJS interop

### Build System

- Turborepo for monorepo management
- tsup for building packages
- pnpm 9.x as package manager
- Node 18+ required

### Testing

- Vitest replaces Jest for unit tests
- Cypress for E2E
- Run with: `pnpm test:unit` / `pnpm test:e2e`

---

## Pro Extensions (Commercial)

Tiptap now has a commercial tier with advanced features:

- **Content AI** - AI-powered writing assistance
- **Comments** - Inline commenting system
- **Collaboration** - Enhanced real-time collaboration
- **Document Conversion** - Import/export various formats

These require a subscription at [tiptap.dev](https://tiptap.dev).

The open-source collaboration backend [Hocuspocus](https://github.com/ueberdosis/hocuspocus) remains free.

---

## Migration Notes

### If You're on Tiptap 1.x

Tiptap 2.x was a complete rewrite. Follow the [official migration guide](https://tiptap.dev/docs/migration).

### If You're on Early Tiptap 2.x

Most things still work. Key changes:
1. Some extensions moved to `@tiptap/extensions` bundle
2. History is now called `UndoRedo`
3. TypeScript is stricter

### Installing Today

```bash
npm install @tiptap/core @tiptap/starter-kit @tiptap/react  # or vue-3
npm install @tiptap/markdown  # if you need markdown
```

---

## Quick Start (Modern Tiptap)

```typescript
import { Editor } from '@tiptap/core'
import StarterKit from '@tiptap/starter-kit'
import { Markdown } from '@tiptap/markdown'
import Image from '@tiptap/extension-image'

const editor = new Editor({
  element: document.querySelector('#editor'),
  extensions: [
    StarterKit,
    Markdown,
    Image.configure({ resize: true }),
  ],
  content: `
# Welcome Back to Tiptap

This is **markdown** content with:

- Bullet lists
- *Italic text*
- \`code\`

The editor can now:
1. Parse this markdown natively
2. Let you resize images
3. Handle RTL languages
  `,
  contentType: 'markdown',
  textDirection: 'auto',
})

// Get your content
const markdown = editor.getMarkdown()
const html = editor.getHTML()
const json = editor.getJSON()
```

---

## Resources

- **Documentation**: [tiptap.dev/docs](https://tiptap.dev/docs)
- **Examples**: [tiptap.dev/examples](https://tiptap.dev/examples)
- **GitHub Discussions**: [github.com/ueberdosis/tiptap/discussions](https://github.com/ueberdosis/tiptap/discussions)
- **Discord**: [discord.gg/WtJ49jGshW](https://discord.gg/WtJ49jGshW)

---

## Summary: The TL;DR

| What You Might Remember | What's New |
|-------------------------|------------|
| Manual markdown handling | Native `@tiptap/markdown` package |
| Fixed-size images | Built-in resize with `resize: true` |
| LTR only | Full RTL/LTR support |
| Client-side rendering only | `@tiptap/static-renderer` for SSR |
| Scattered utility extensions | Bundled in `@tiptap/extensions` |
| Community collaboration tools | Better primitives + Hocuspocus |
| JavaScript-first | TypeScript-first with strict types |

Welcome back. The editor got a lot more capable while you were away.

---

*Last updated: December 2025 (Tiptap v3.14.0)*
