# Copilot Instructions - JS Course

## Project Overview
This is a beginner JavaScript learning course with practice exercises. Each `.html` file is a standalone lesson demonstrating core JavaScript concepts through interactive examples.

## File Structure & Purpose

- **04website.html**: Introduces basic HTML structure with inline JavaScript (`<script>` tags), button interactions with `onclick`, and console logging
- **05variables.html**: Demonstrates variable declaration using `let` keyword and basic console output
- **4i.html**: E-commerce practice example with multiple buttons, CSS classes for styling, and function callbacks

## Key Patterns

### JavaScript in HTML
- JavaScript code is embedded directly in `<script>` tags within the HTML `<body>`
- All exercises use inline scripts, no external `.js` files
- Example: `<script>let variable1 = 3; console.log(2);</script>`

### Interactivity
- HTML buttons use `onclick` attribute for event binding
- Simple interactions: `onclick="alert('message')"` for immediate feedback
- Named functions for complex behavior: `onclick="bt2()"` calls function defined in script
- Example in 4i.html: Two buttons with different behaviors (inline alert vs. function call)

### DOM & Styling
- CSS classes define button styles (`.b1`, `.b2` with background colors)
- Classes are applied via `class` attribute, not dynamic manipulation
- Current exercises don't use JavaScript for DOM manipulation

## Conventions

- **Variable naming**: Simple, descriptive (e.g., `variable1`, `bt2` for button 2)
- **Comments**: Single-line `//` comments explain intent
- **Console output**: Use `console.log()` for debugging and output
- **Commented code**: Lines like `//alert('hello');` show disabled experiments

## When Adding New Lessons

1. Create a new `.html` file with semantic naming (e.g., `06functions.html`)
2. Include `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>` structure
3. Place JavaScript in `<script>` tags within `<body>`
4. Add inline comments explaining the concept demonstrated
5. Use `console.log()` or `alert()` for output verification
6. Reference existing files as style templates (spacing, indentation)

## Testing Approach

- Open HTML files directly in a browser
- Use browser's Developer Tools (F12) Console tab to verify `console.log()` output
- Interact with UI elements (buttons) to test `onclick` behavior
