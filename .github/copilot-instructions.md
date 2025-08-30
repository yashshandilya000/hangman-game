# Copilot Instructions for Hangman Vue Project

## Project Overview
- This is a Vue 3 project scaffolded with Vite. The main entry point is `src/main.js`, which mounts the root component `App.vue`.
- The core game logic and UI are implemented in `src/components/Hangman.vue`.
- Static assets (SVGs, styles) are located in `src/assets/` and `public/`.

## Architecture & Patterns
- Uses Vue 3 Single File Components (SFCs) with `<script setup>` syntax for concise logic and reactivity.
- All game state and UI logic for Hangman are encapsulated in the `Hangman.vue` component. Other components can be added to `src/components/` if needed.
- Global styles are in `src/style.css`. Component-scoped styles are defined within each `.vue` file.
- No Vuex or Pinia state management; state is local to components.

## Developer Workflows
- **Development:**
  - Start dev server: `npm run dev` (uses Vite)
  - Hot module replacement is enabled by default.
- **Build:**
  - Production build: `npm run build`
  - Output is generated in `dist/`
- **Preview:**
  - Preview production build: `npm run preview`
- **No test framework is present** by default. If adding tests, place them in a `tests/` directory and document conventions here.

## Conventions & Integration Points
- Use `<script setup>` in all new Vue components for consistency.
- Import assets using relative paths from `src/assets/` or `public/`.
- Keep game logic inside `Hangman.vue` unless refactoring for reuse.
- External dependencies are managed via `package.json`. Key dependencies: `vue`, `vite`.
- No custom build steps or nonstandard Vite plugins detected.

## Example: Adding a New Component
1. Create `src/components/MyComponent.vue` using `<script setup>`.
2. Import and use it in `App.vue`:
   ```js
   import MyComponent from './components/MyComponent.vue'
   ```
3. Register in the template section of `App.vue`.

## Key Files
- `src/main.js`: App entry point
- `src/App.vue`: Root component
- `src/components/Hangman.vue`: Main game logic
- `vite.config.js`: Vite configuration
- `package.json`: Dependency management

---
_If you add new workflows, conventions, or architectural changes, update this file to keep Copilot agents productive._
