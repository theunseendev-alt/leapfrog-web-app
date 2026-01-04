# Leapfrog Notes - VS Code Extension

A VS Code extension that lets you **right-click to add change notes** for AI coding assistants. Collect notes about what you want to change, then copy them all to send to your AI assistant.

## Features

- **Right-click context menu**: Click "Add Change Note" on any code to describe what you want to change
- **Keyboard shortcut**: Use `Ctrl+Shift+N` (or `Cmd+Shift+N` on Mac) to quickly add notes
- **Notes panel**: View all your notes in the Explorer sidebar under "Change Notes"
- **Copy for AI**: One-click copy all pending notes to clipboard in AI-friendly format
- **Persistent storage**: Notes are saved per-workspace and persist across sessions

## Usage

1. **Add a note**: 
   - Right-click on code → "Add Change Note"
   - Or select code and press `Ctrl+Shift+N`
   - Type what change you want to make

2. **View notes**: 
   - Check the "Change Notes" panel in the Explorer sidebar
   - Or use Command Palette → "Show All Notes"

3. **Send to AI**:
   - Click "📋 Copy notes for AI" in the notes panel
   - Or use Command Palette → "Copy Notes for AI"
   - Paste into your AI chat!

4. **Clear notes**:
   - Click "🗑️ Clear all notes" in the panel
   - Or use Command Palette → "Clear All Notes"

## Example Note Format

When you copy notes for AI, they're formatted like this:

```
Apply these change notes:

#1: Make this function handle null values
   File: src/utils.ts:42
   Selected: "function processData(data)"

#2: Add loading spinner here
   File: src/components/Button.tsx:15

#3: Change button color to blue
   File: src/styles.css:23
   Selected: "background: red;"
```

## Commands

- `Leapfrog: Add Change Note` - Add a new change note
- `Leapfrog: Show All Notes` - Display all notes in a modal
- `Leapfrog: Copy Notes for AI` - Copy all pending notes to clipboard
- `Leapfrog: Clear All Notes` - Remove all notes

## Keyboard Shortcuts

| Command | Windows/Linux | Mac |
|---------|--------------|-----|
| Add Change Note | `Ctrl+Shift+N` | `Cmd+Shift+N` |

## Installation

### From VSIX (Local Install)
1. Build the extension: `npm run compile`
2. Package it: `npx vsce package`
3. Install the `.vsix` file via VS Code Extensions menu

### Development
1. Clone this repository
2. Run `npm install`
3. Run `npm run compile`
4. Press `F5` to launch Extension Development Host

## Requirements

- VS Code 1.85.0 or higher

## License

MIT
