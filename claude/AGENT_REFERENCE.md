# Tiptap Agent Reference Guide

> **Knowledge Cutoff Update**: This document covers changes to Tiptap from v2.4.0 (May 2024) through v3.14.0 (December 2025). If your training data predates January 2025, this guide will help you understand the current state of the library.

## Overview

Tiptap has undergone significant evolution, moving from the v2.x series to v3.x with major new features. The library remains a headless, framework-agnostic rich text editor built on ProseMirror, but now includes first-class Markdown support, native RTL/LTR handling, resizable media, and improved collaborative editing primitives.

---

## Critical Changes for Agents

### 1. New Package Structure

**New Packages (not in older training data):**
- `@tiptap/markdown` - Bidirectional markdown parsing/serialization
- `@tiptap/extension-twitch` - Twitch embed support
- `@tiptap/static-renderer` - Server-side HTML/React/Markdown rendering

**Deprecated Extensions Moved:**
The following are now in `packages-deprecated/`:
- `extension-character-count` (now in `@tiptap/extensions`)
- `extension-dropcursor` (now in `@tiptap/extensions`)
- `extension-focus` (now in `@tiptap/extensions`)
- `extension-gapcursor` (now in `@tiptap/extensions`)
- `extension-history` (now in `@tiptap/extensions` as `undo-redo`)
- `extension-placeholder` (now in `@tiptap/extensions`)
- List-related extensions consolidated into `@tiptap/extension-list`
- Task-related extensions consolidated into `@tiptap/extension-list`
- Table cell/header/row extensions consolidated into `@tiptap/extension-table`

### 2. TypeScript Module Resolution

**IMPORTANT**: The project has migrated from `node` to `nodenext` module resolution. When writing code:

```typescript
// Correct (with .js extension for ESM)
import { Editor } from '@tiptap/core'
import { Markdown } from '@tiptap/markdown'

// Internal imports use .js extension
import { someHelper } from './helpers.js'
```

### 3. The `@tiptap/extensions` Bundle Package

This package now exports commonly used utility extensions:
- `CharacterCount`
- `Dropcursor`
- `Focus`
- `Gapcursor`
- `Placeholder`
- `Selection`
- `TrailingNode`
- `UndoRedo` (replaces History)

---

## Major New Features

### Markdown Support (`@tiptap/markdown`)

The most significant addition since v3.7.0. Provides full bidirectional markdown support.

**Basic Usage:**
```typescript
import { Editor } from '@tiptap/core'
import { Markdown } from '@tiptap/markdown'
import StarterKit from '@tiptap/starter-kit'

const editor = new Editor({
  extensions: [StarterKit, Markdown],
  content: '# Hello World\n\nThis is **markdown** content.',
  contentType: 'markdown', // NEW: Tells editor content is markdown
})

// Get markdown output
const markdown = editor.getMarkdown()

// Parse markdown to JSON
const json = editor.markdown.parse('# New Content')

// Serialize JSON to markdown
const md = editor.markdown.serialize(editor.getJSON())
```

**Content Commands with Markdown:**
```typescript
// All content commands now support contentType option
editor.commands.setContent('# New Content', { contentType: 'markdown' })
editor.commands.insertContent('**bold text**', { contentType: 'markdown' })
editor.commands.insertContentAt(10, '- list item', { contentType: 'markdown' })
```

**Markdown Extension Options:**
```typescript
Markdown.configure({
  indentation: { style: 'space', size: 2 }, // or 'tab'
  marked: customMarkedInstance, // Optional custom marked instance
  markedOptions: { /* marked.js options */ }
})
```

### ResizableNodeView (v3.10.0+)

A new NodeView class in `@tiptap/core` for making elements resizable:

```typescript
import { ResizableNodeView } from '@tiptap/core'

// In your extension's addNodeView()
addNodeView() {
  return ({ node, getPos, editor }) => {
    const img = document.createElement('img')
    img.src = node.attrs.src

    return new ResizableNodeView({
      element: img,
      node,
      editor,
      getPos,
      onResize: (width, height) => {
        img.style.width = `${width}px`
        img.style.height = `${height}px`
      },
      onCommit: (width, height) => {
        editor.commands.updateAttributes('image', { width, height })
      },
      onUpdate: (node) => true,
      options: {
        directions: ['bottom-right', 'bottom-left'], // Corner handles
        min: { width: 100, height: 100 },
        max: { width: 1000, height: 800 },
        preserveAspectRatio: true,
        className: {
          container: 'resize-container',
          wrapper: 'resize-wrapper',
          handle: 'resize-handle',
          resizing: 'is-resizing'
        },
        createCustomHandle: (direction) => {
          // Return custom handle HTMLElement
          const handle = document.createElement('div')
          handle.className = 'my-custom-handle'
          return handle
        }
      }
    })
  }
}
```

**Image Extension Now Has Resize:**
```typescript
import Image from '@tiptap/extension-image'

Image.configure({
  resize: true, // Enables built-in resize functionality
})
```

### RTL/LTR Text Direction (v3.11.0+)

Native bidirectional text support:

```typescript
const editor = new Editor({
  // Global text direction
  textDirection: 'rtl', // 'ltr', 'rtl', or 'auto'
})

// Commands for per-node direction
editor.commands.setTextDirection('rtl')
editor.commands.unsetTextDirection()
```

### MappablePosition for Collaboration (v3.12.0+)

New API for tracking positions across collaborative transactions:

```typescript
import { MappablePosition } from '@tiptap/core'
import { CollaborationMappablePosition, createMappablePosition } from '@tiptap/extension-collaboration'

// Create a mappable position
const pos = editor.utils.createMappablePosition(42)

// Update position after transaction
const { position, mapResult } = editor.utils.getUpdatedPosition(pos, transaction)

// For collaboration with Y.js
const collabPos = createMappablePosition(42, editor.state)
```

### UniqueID Server-Side Generation (v3.6.0+)

Generate unique IDs without an editor instance:

```typescript
import { generateUniqueIds } from '@tiptap/extension-unique-id'
import { UniqueID } from '@tiptap/extension-unique-id'
import StarterKit from '@tiptap/starter-kit'

const docWithIds = generateUniqueIds(tiptapJson, [
  StarterKit,
  UniqueID.configure({ types: ['paragraph', 'heading'] })
])
```

### Static Renderer

Server-side rendering of Tiptap content:

```typescript
// HTML String rendering
import { renderToHTMLString } from '@tiptap/static-renderer'

const html = renderToHTMLString(tiptapJson, extensions)

// React rendering
import { renderToReactElement } from '@tiptap/static-renderer'

const element = renderToReactElement(tiptapJson, extensions)

// Markdown rendering
import { renderToMarkdown } from '@tiptap/static-renderer'

const markdown = renderToMarkdown(tiptapJson, extensions)
```

---

## API Changes to Note

### Editor Options

New options available:
```typescript
new Editor({
  // Content type (v3.7.0+)
  contentType: 'json' | 'html' | 'markdown',

  // Text direction (v3.11.0+)
  textDirection: 'ltr' | 'rtl' | 'auto',

  // Element mounting options (enhanced)
  element: HTMLElement | { mount: HTMLElement } | ((el: HTMLElement) => void) | null
})
```

### Editor Instance Properties

New properties:
```typescript
editor.markdown // MarkdownManager instance (if Markdown extension loaded)
editor.getMarkdown() // Serialize to markdown string

editor.utils.getUpdatedPosition(position, transaction)
editor.utils.createMappablePosition(pos)
```

### Commands Exported from Core

All commands are now exported from `@tiptap/core`:
```typescript
import { commands } from '@tiptap/core'

// Access command types for custom extensions
commands.setContent
commands.insertContent
commands.updateAttributes
// etc.
```

### Extension Manager

New property:
```typescript
editor.extensionManager.baseExtensions // Unflattened array of extensions
```

---

## Common Patterns

### Creating a Modern Tiptap Editor

```typescript
import { Editor } from '@tiptap/core'
import StarterKit from '@tiptap/starter-kit'
import { Markdown } from '@tiptap/markdown'
import Image from '@tiptap/extension-image'

const editor = new Editor({
  extensions: [
    StarterKit,
    Markdown,
    Image.configure({ resize: true }),
  ],
  content: initialMarkdown,
  contentType: 'markdown',
  textDirection: 'auto',
})
```

### BubbleMenu and FloatingMenu appendTo

Both menus now support dynamic `appendTo`:

```typescript
import { BubbleMenu } from '@tiptap/extension-bubble-menu'

BubbleMenu.configure({
  appendTo: () => document.querySelector('.my-container'),
})

// In React/Vue, pass as prop:
<BubbleMenu appendTo={() => containerRef.current} />
```

### Table Column Width from Colgroup

Table cells now parse `colwidth` from parent `<colgroup>` when not on the cell itself. No code change needed - this is automatic during HTML parsing.

---

## Bug Fixes to Be Aware Of

1. **UniqueID + TrailingNode Loop**: Fixed infinite transaction loop when using both extensions together (v3.10.5+)

2. **React NodeView Position**: Fixed invalid `getPos()` positions during React/ProseMirror render cycle sync issues (v3.12.0+)

3. **Vue 2 BubbleMenu**: Fixed registration lifecycle issues (v3.10.6+)

4. **Emoji Collaboration**: Fixed errors with certain emoji combinations in collaborative editing (v3.10.5+)

5. **Static Renderer Self-Closing Tags**: Fixed incorrect self-closing tags for `<iframe>`, `<script>`, etc. (v3.10.8+)

6. **Markdown Marks Across Hard Breaks**: Marks no longer incorrectly persist across `<br>` in markdown output (v3.10.3+)

---

## Testing

The project now uses Vitest (v4.0.7+) for unit testing:

```bash
pnpm test:unit      # Run tests
pnpm test:unit:dev  # Watch mode
pnpm test:e2e       # Cypress E2E tests
```

---

## Build & Package Management

- **Package Manager**: pnpm 9.15.4
- **Node Version**: 18+
- **Build Tool**: tsup
- **Monorepo Tool**: Turborepo

---

## Version Reference

| Feature | Minimum Version |
|---------|----------------|
| Markdown package | 3.7.0 |
| ResizableNodeView | 3.10.0 |
| Image resize | 3.10.0 |
| RTL/LTR support | 3.11.0 |
| MappablePosition | 3.12.0 |
| Twitch extension | 3.14.0 |
| UniqueID server-side | 3.6.0 |

---

## Quick Debugging Tips

1. **Check for extension conflicts**: UniqueID + TrailingNode previously caused loops
2. **Markdown not working?**: Ensure `Markdown` extension is added AND `contentType: 'markdown'` is set
3. **Resize handles not appearing?**: Check `editor.isEditable` - handles hide in read-only mode
4. **Position mapping in collab?**: Use `CollaborationMappablePosition` not base `MappablePosition`
5. **TypeScript errors?**: Check you're using `nodenext` module resolution

---

*Last updated: December 2025 (v3.14.0)*
