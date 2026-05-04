# GEMINI.md - HAGAR Pro

## Project Overview
HAGAR Pro is an interactive, open-source educational platform designed to help Canadian hang glider and paraglider pilots prepare for the Transport Canada **Hang Glider Air Regulations (HAGAR)** exam. It is built using **Astro** and the **Starlight** documentation framework, providing a structured curriculum, interactive quizzes, and progress tracking.

### Key Technologies
- **Framework:** [Astro](https://astro.build/) with [Starlight](https://starlight.astro.build/)
- **Components:** [React](https://react.dev/) (for interactive tools and quizzes)
- **State Management:** [Nanostores](https://github.com/nanostores/nanostores) (with persistent storage for progress tracking)
- **Content:** MDX (Markdown with JSX)
- **Tooling:** [oxlint](https://oxc-project.github.io/docs/guide/usage/linter.html) and [oxfmt](https://oxc-project.github.io/docs/guide/usage/formatter.html) for fast linting and formatting.

## Project Structure
- `src/content/docs/curriculum/`: Contains the core course content, organized by section (1-7).
- `src/components/`: Custom UI components, including:
    - `quiz/`: Quiz logic and components.
    - `starlight/`: Custom Starlight overrides (Head, Footer, etc.).
    - `tools/`: Interactive learning tools (e.g., map tools).
- `src/lib/stores/`: State management for user progress.
- `src/assets/`: Static assets, images, and diagrams.

## Building and Running

### Development
To start the development server with live reloading:
```bash
npm run dev
# or
pnpm dev
```

### Production Build
To build the site for production:
```bash
npm run build
# or
pnpm build
```
The output will be in the `dist/` directory.

### Linting and Formatting
This project uses `oxlint` and `oxfmt` for high-performance code quality checks.
```bash
# Run linter
npm run lint

# Run formatter
npm run fmt

# Fix linting issues automatically
npm run lint:fix
```

## Development Conventions

### Content Management
- **Curriculum Files:** All course lessons are MDX files located in `src/content/docs/curriculum/`.
- **Quizzes:** Each section typically ends with a `quiz-*.mdx` file that imports and utilizes the `<Quiz />` component.
- **Images:** Use optimized images in `src/assets/`. Starlight/Astro will handle optimization during build.

### Coding Standards
- **Components:** Prefer React for complex interactive state; use Astro components for static or low-interactivity UI.
- **Styling:** Custom styles are located in `src/styles/custom.css` and integrated via `astro.config.mjs`.
- **State:** Use Nanostores for any state that needs to persist across pages (like lesson completion).

### Git Workflow
- The project uses `husky` and `lint-staged` to ensure code is formatted before committing.
