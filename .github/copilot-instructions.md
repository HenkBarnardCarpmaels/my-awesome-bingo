# Copilot Instructions for Soc Ops

## Before Starting
- [ ] `npm run lint` — Fix any linting errors
- [ ] `npm run build` — Verify TypeScript & Vite build succeeds
- [ ] `npm run test` — All unit tests pass

## Project Overview

**Soc Ops**: Social bingo game for mixers. Players match others to bingo squares, racing to get 5 in a row.

**Stack**: React 19 + TypeScript + Tailwind CSS 4 + Vite + Vitest

## Architecture

**State Management**: `useBingoGame()` hook is the single source of truth
- Game state: `'start' | 'playing' | 'bingo'`
- Board: 25 squares (24 shuffled questions + 1 free space at center/index 12)
- Persistence: LocalStorage with version validation
- Win detection: Scans all 12 lines (5 rows + 5 cols + 2 diagonals)

**Data Flow**:
1. `StartScreen` → `useBingoGame.startGame()` → `generateBoard()` (shuffle + place free space)
2. Player clicks square → `handleSquareClick()` → `toggleSquare()` → re-render
3. `checkBingo()` detects win → set modal + highlight squares
4. State persists to LocalStorage

**Key Files**:
- `src/hooks/useBingoGame.ts`: State management & persistence
- `src/utils/bingoLogic.ts`: Pure functions (board generation, win detection)
- `src/data/questions.ts`: Question pool (add new prompts here)
- `src/components/`: Component tree rooted at App.tsx

## Code Patterns

**React**: Hooks over components, typed props (no `any`), immutable state updates via `map()` & spread operators

**Naming**: Square IDs are 0–24 indices; `isMarked` = clicked; `isFreeSpace` = center; use `BingoLine` terms (`row`, `column`, `diagonal`)

**Tailwind CSS 4**: Utility-first only (no custom CSS), responsive prefixes (`sm:`, `md:`, `lg:`), flex layouts preferred

**TypeScript**: Strict mode, type guards (e.g., `validateStoredData()` before parsing), generic utilities (`shuffleArray<T>()`)

## Common Tasks

**Add questions**: Edit `src/data/questions.ts`

**Add game state**: Update `GameState` type, extend `useBingoGame()` state machine

**New component**: Create in `src/components/`, export from parent, type all props

**Styling**: Tailwind classes only in JSX (no separate CSS files)

**Board layout**: Modify `BingoBoard.tsx` with CSS Grid

**Persistence**: Bump `STORAGE_VERSION` in `useBingoGame.ts` if schema changes

**Testing**: Unit tests in `src/utils/bingoLogic.test.ts` using Vitest + `@testing-library/react`

## Commands

```bash
npm run dev     # Vite dev server (auto-reload)
npm run build   # TypeScript check + bundle
npm run lint    # ESLint
npm run test    # Vitest (run once)
```

**Deployment**: Push to `main` → GitHub Actions auto-publishes to GitHub Pages (enable in repo Settings)
