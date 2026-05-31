# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A collection of browser-based games built as single self-contained HTML files. No build system, no dependencies, no server — open directly in a browser.

## Running the games

Open any `.html` file directly in a browser. On Windows/WSL:

```
cmd.exe /c start "" "C:\Users\rober\OneDrive\Bureaublad\ClaudeCodeTest\<filename>.html"
```

## Architecture

Each game is a single `.html` file with inline `<style>` and `<script>` — no external assets or frameworks. All game state lives in plain JS variables; there is no module system.

## Visual conventions

All games share the same dark theme:

- Background: `#1a1a2e`
- Cards/cells: `#16213e`
- Accent/hover: `#0f3460`
- Primary red: `#e94560`
- Secondary teal: `#a8dadc`
- Font: `'Segoe UI', sans-serif`
- Rounded corners (`border-radius: 10–12px`), subtle scale transforms on hover, smooth `transition` on interactive elements

New games should follow these same styles for visual consistency.
