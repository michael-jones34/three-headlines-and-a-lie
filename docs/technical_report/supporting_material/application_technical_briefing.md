# Three Headlines and a Lie (3H1L) — Application Technical Briefing

**Source basis:** Direct inspection of the repository codebase, configuration, database migrations, test suite, task specifications, code review records, and Git history.
**Intended use:** Factual reference for drafting the application section of the Three Headlines and a Lie technical report.

---

## 1. Application Purpose and Functionality

### 1.1. Purpose
Three Headlines and a Lie (3H1L) is a browser-based quiz game built as the user-facing component of the 3H1L machine learning project. In each question, the player is presented with four news headlines—three genuine headlines and one fabricated headline—and must identify which headline is the lie. At the end of a game, the player can compare their accuracy against fixed benchmark accuracies from 12 machine learning and language-model baselines, optionally contribute their score to an aggregate human-accuracy statistic and community leaderboard, and share their result.

### 1.2. Main User Journeys
The primary application flow is managed in `web/src/components/Game.tsx` via a `screen` state (`"start" | "playing" | "submit" | "results" | "leaderboard"`) and an orthogonal `showModels` boolean overlay:

1. **Initialisation (`loading` / `loadError`):** On mount, `Game` fetches `/data/app_quizzes.json` and validates its structure with `validateQuizzes` (`web/src/lib/game.ts`). While loading, a placeholder card is shown; if fetching or validation fails, an error screen is displayed.
2. **Start screen (`screen === "start"`):** Introduces the game, credits the author (Michael Jones, with links to LinkedIn and GitHub) and the source material (Morning Brew), states the total number of available questions (`quizData.length`, 67) and the minimum required to finish (`MIN_QUESTIONS = 10`), and provides:
   - **Start game** button (`startGame()`).
   - **View community leaderboard** button (navigates to `screen === "leaderboard"`).
   - **About this project** collapsible `<details>` section summarising the dataset curation and modelling work.
3. **Gameplay (`screen === "playing"`):**
   - Questions are presented one at a time from a freshly shuffled copy of the 67 quizzes (`shuffleQuizzes(quizData)`).
   - Each question displays four headlines labelled `A.` through `D.` in their original dataset order.
   - Selecting a headline (`chooseAnswer`) immediately locks the question (`selectedAnswer !== null`), records an `AnswerRecord` in `answerHistory`, updates the running score (`Score: X/Y`), highlights the correct and selected options, reveals all four external links (`GIF` for the fabricated headline, `Source article` for the three real headlines), and displays a feedback banner with the Morning Brew issue date.
   - Once at least `MIN_QUESTIONS` (10) questions have been answered, a **Finish game** button appears alongside **Next question**, allowing the player to end early or continue up to all 67 questions. On the final question (`currentIndex === gameQuizzes.length - 1`), the primary button label changes to **View results** and transitions to `screen === "submit"`.
4. **Score contribution screen (`screen === "submit"`):**
   - Displays the player's accuracy percentage and raw score (`correctCount` out of `answerHistory.length`).
   - Provides a **Share your result** toggle menu with outbound links for LinkedIn, Facebook, X, Threads, WhatsApp, and a **Copy link** button.
   - Offers two score-contribution modes (if not already submitted):
     - **Contribute anonymously:** Submits the attempt with `leaderboardOptIn: false` and `displayName: null` so it counts only toward the aggregate human-accuracy statistic.
     - **Also appear on the leaderboard:** Requires entering 1–3 non-whitespace characters as display initials, confirmed via a **Confirm** button (`validateDisplayName`) before **Submit score** is enabled.
   - Players can bypass submission entirely via **Skip and view results**.
5. **Results and model comparison (`screen === "results"`):**
   - Displays the player's final accuracy and question count.
   - Shows the player's competition rank (`calculateRank`) against the 12 benchmark models (`model_results.json`), plus a sorted comparison table combining `"You"`, all 12 models, and `"Human average"` (fetched from Supabase via `fetchHumanStats()`, or `"Unavailable"` if null).
   - Includes a **What are these models?** link that opens the `showModels` view, and explicit caveats explaining why neither the player's score nor the human average is a like-for-like comparison with the models.
   - Renders the paginated `CommunityLeaderboard` component when Supabase is configured and not in `"idle"`/`"unconfigured"` state.
   - Provides a **Play again** button that calls `startGame()` with a fresh shuffle and a new `attemptId`.
6. **Community leaderboard (`screen === "leaderboard"`):**
   - Accessible directly from the start screen (and also embedded on the results screen). Displays approved, opted-in player entries paginated at 50 entries per page (`LEADERBOARD_PAGE_SIZE = 50`).
7. **Model explanations (`showModels === true`):**
   - Lists all 12 benchmark entries grouped with their category label (e.g., `Baseline`, `Traditional machine learning`, `Transformer classifier`, `Generative large language model`) and plain-language descriptions from `MODEL_EXPLANATIONS` in `Game.tsx`.

### 1.3. Quiz Presentation, Answering, and Scoring
- **Shuffling and ordering:** `shuffleQuizzes` (`web/src/lib/game.ts`) performs a Fisher-Yates shuffle on a shallow copy of the 67-item quiz array at the start of each game, ensuring no quiz repeats within a session. The four headlines within each quiz are never reordered, preserving the original dataset positions.
- **Scoring:** `calculateCorrectCount` counts entries in `answerHistory` where `correct === true`. Player accuracy is computed in `Game.tsx` as `correctCount / answerHistory.length` (0 when empty) and formatted as a whole percentage via `formatPercent` (`(value * 100).toFixed(0)%`).
- **Ranking:** `calculateRank(accuracy, BENCHMARK_RESULTS)` in `web/src/lib/game.ts` uses standard competition ranking (`1 +` the count of models whose accuracy is strictly greater than the player's accuracy). Note that `"Human average"` is included in the results table (`rankedResults`) but is not included in `BENCHMARK_RESULTS` passed to `calculateRank`.

---

## 2. Architecture and Technology

### 2.1. Overall Architecture
The application is a **static-exported single-page application (SPA)** hosted on Vercel (`output: "export"` in `web/next.config.ts`), paired with **Supabase** (PostgreSQL + PostgREST RPC/table API) for optional persistent score storage and leaderboard retrieval.

- There is **no Next.js server runtime**, **no API routes**, **no server-side ML inference**, and **no user authentication**.
- All game logic, shuffling, validation, and UI state execute entirely in the browser.
- The frontend (`web/`) is self-contained and has no runtime dependency on the repository-root Python/ML directories (`data/`, `models/`, `scripts/`, `notebooks/`).

### 2.2. Frontend Framework and Key Libraries
Defined in `web/package.json`:
- **Framework:** Next.js `^16.4.6` using the App Router (`web/src/app/`).
- **UI Library:** React `19.3.0` and `react-dom` `19.3.0`.
- **Language:** TypeScript `^5` (`strict: true` in `web/tsconfig.json`).
- **Styling:** Tailwind CSS `^4` with `@tailwindcss/turbopack` `^4` (configured in `web/next.config.ts` and imported in `web/src/app/globals.css`).
- **Markdown Rendering:** `react-markdown` `^10.1.0` (used in `Game.tsx` to render headline text, supporting inline formatting such as italics or emphasis).
- **Database Client:** `@supabase/supabase-js` `^2.118.0`.
- **Testing and Linting:** `vitest` `^2.1.9`, `eslint` `^9`, `eslint-config-next` `16.4.2`.

### 2.3. Backend Services, Database, and Data Storage
1. **Static Quiz Data (`web/public/data/app_quizzes.json`):**
   - Served as a static asset and fetched by the browser at runtime via `fetch("/data/app_quizzes.json")`.
   - Contains 67 quiz objects.
2. **Bundled Model Results (`web/src/data/model_results.json`):**
   - Imported statically at build time in `Game.tsx`.
   - Maps 12 model names to fixed test-set accuracy floats.
3. **Browser In-Memory State:**
   - All active game state (`gameQuizzes`, `currentIndex`, `answerHistory`, `attemptId`, `screen`, submission status) lives in React component state inside `Game.tsx`. There is no `localStorage` or `sessionStorage` persistence; refreshing the page resets the session.
4. **Supabase PostgreSQL (`supabase/migrations/`):**
   - **`0001_create_attempts.sql`:** Creates `public.attempts` with:
     - `id uuid primary key default gen_random_uuid()`
     - `attempt_id uuid not null unique`
     - `created_at timestamptz not null default now()`
     - `questions_answered smallint not null` (`CHECK (questions_answered between 10 and 67)`)
     - `correct_count smallint not null` (`CHECK (correct_count between 0 and questions_answered)`)
     - `accuracy numeric(6, 5) generated always as (round(correct_count::numeric / questions_answered, 5)) stored`
     - `display_name text`
     - `leaderboard_opt_in boolean not null default false`
     - `status text not null default 'pending'` (`CHECK (status in ('pending', 'approved', 'rejected'))`)
     - Cross-column `CHECK` constraints enforcing that `leaderboard_opt_in = true` requires `display_name ~ '^\S{1,3}$'` and `leaderboard_opt_in = false` requires `display_name is null`.
   - **Access Control & Row-Level Security (RLS):**
     - RLS is enabled on `public.attempts`. All default table privileges are revoked from `public`, `anon`, and `authenticated`, and only column-level `INSERT` on `(attempt_id, questions_answered, correct_count, display_name, leaderboard_opt_in)` is granted to `anon` and `authenticated`.
     - Policy `anon_insert_pending_only` allows inserts only when `status = 'pending'` and all range/name rules hold. No `SELECT`, `UPDATE`, or `DELETE` policy exists for public roles.
   - **`0002_leaderboard_read_hardening.sql`:**
     - Drops the `public.leaderboard` view (originally created in `0001`) so internal `id` UUIDs and `created_at` timestamps are never exposed.
     - Replaces `idx_attempts_leaderboard` with `idx_attempts_leaderboard_rank` ordered by `(accuracy desc, correct_count desc, created_at asc, id asc)` where `status = 'approved' and leaderboard_opt_in = true`.
     - Defines `public.get_leaderboard(page_number int default 1, page_size int default 50)` as a `SECURITY DEFINER` SQL function (`set search_path = ''`, `stable`) returning only `(display_name, accuracy, correct_count, questions_answered)` with `page_size` clamped to `1..50`.
     - Updates `public.get_human_stats()` (`SECURITY DEFINER`, `set search_path = ''`, `stable`) to return `(approved_attempts, total_answers, micro_accuracy)` across `status = 'approved' and questions_answered > 0`.

### 2.4. External APIs and Services
- **Supabase API:** Accessed client-side via `supabase` in `web/src/lib/supabase.ts` using `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (publishable/anon key only). If either variable is unset, `supabase` is `null` and all scoring/leaderboard functions degrade gracefully.
- **Google Fonts:** `Geist`, `Geist_Mono`, and `Source_Serif_4` loaded via `next/font/google` in `web/src/app/layout.tsx`.
- **External Outbound Links:**
  - Headline links in `app_quizzes.json` (news article URLs for real headlines; Giphy GIF URLs for fabricated headlines).
  - Author/source links on the start screen (LinkedIn, GitHub, Morning Brew).
  - Social share intent URLs on the submit screen (LinkedIn, Facebook, X, Threads, WhatsApp).

### 2.5. Component Interaction
- `web/src/app/layout.tsx`: Defines fonts, OpenGraph/page metadata, and the HTML/body shell.
- `web/src/app/page.tsx`: Entry point at `/` that renders `<Game />`.
- `web/src/components/Game.tsx`: Root client component (`"use client"`) owning quiz loading, state machine, transitions, Supabase async calls, and rendering for all screens except the leaderboard table markup.
- `web/src/components/CommunityLeaderboard.tsx`: Pure presentational component receiving `status`, `entries`, `page`, `hasNext`, `pageSize`, `onPrevious`, and `onNext` props from `Game`.
- `web/src/lib/game.ts`: Pure TypeScript domain types (`Headline`, `Quiz`, `AnswerRecord`), constants (`MIN_QUESTIONS = 10`, `TOTAL_QUIZZES = 67`), `validateQuizzes`, `shuffleQuizzes`, `calculateCorrectCount`, `generateAttemptId`, and `calculateRank`.
- `web/src/lib/scoring.ts`: Supabase integration wrappers (`validateDisplayName`, `submitAttempt`, `fetchLeaderboard`, `fetchHumanStats`).
- `web/src/lib/supabase.ts`: Nullable Supabase client singleton.

---

## 3. Data and Application Logic

### 3.1. Quiz Content Storage, Retrieval, and Presentation
Each record in `web/public/data/app_quizzes.json` has the schema:
- `_id: string`
- `date: string` (YYYY-MM-DD Morning Brew issue date)
- `source_url: string` (Morning Brew issue URL)
- `headlines: Array<{ text: string; url: string }>` (length 4)
- `answer: number` (zero-based index `0..3` of the fabricated headline)

On initial mount, `Game.tsx` fetches `/data/app_quizzes.json` and passes the parsed JSON to `validateQuizzes` (`web/src/lib/game.ts`). `validateQuizzes` verifies that the root value is a non-empty array and that every item has valid types, exactly 4 headlines with string `text` and `url`, and an integer `answer` in `[0, 3]`. Note that `source_url` is validated and stored on each `Quiz` object, though it is not currently rendered in the UI.

Headlines are rendered inside `<button>` elements using `ReactMarkdown` with a custom `p` component (`<span>`) so inline Markdown renders cleanly inside button text.

### 3.2. Determining and Recording Results
- **Local attempt tracking:** `attemptId` is initialised via `generateAttemptId()` (`crypto.randomUUID()`) when `Game` mounts and regenerated on each `startGame()` call.
- **Submission flow (`submitAttempt` in `web/src/lib/scoring.ts`):**
  1. Validates `attemptId` non-empty, `questionsAnswered` in `[10, 67]`, `correctCount` in `[0, questionsAnswered]`, and the `leaderboardOptIn` / `displayName` invariant (calling `validateDisplayName`). Invalid inputs return `{ ok: false, reason: "validation" }`.
  2. Returns `{ ok: false, reason: "unconfigured" }` if `supabase` is `null`.
  3. Inserts a row into `public.attempts`. `status` is omitted so the database default (`'pending'`) applies.
  4. Handles Postgres unique constraint violation `error.code === "23505"` by returning `{ ok: false, reason: "duplicate" }`, and other errors as `{ ok: false, reason: "network" }`.
- **Moderation and aggregation:** Per `supabase/README.md`, new submissions remain `'pending'` until manually reviewed in Supabase Studio and updated to `'approved'` or `'rejected'`. Only `'approved'` rows contribute to `get_human_stats()` (micro-average `SUM(correct_count) / SUM(questions_answered)`), and only `'approved'` rows with `leaderboard_opt_in = true` appear in `get_leaderboard()`.

### 3.3. User Interaction and State Handling
- **Concurrency and transition guards:**
  - `isTransitioningRef` prevents overlapping screen or question transitions and disables navigation buttons during fade/height animations.
  - `isSubmittingRef` and checks on `submitStatus` (`"submitted"` or `"duplicate"`) prevent duplicate score submissions from rapid clicks.
  - `selectedAnswer !== null` prevents changing an answer once selected.
- **Leaderboard pagination:** `Game.tsx` fetches `LEADERBOARD_PAGE_SIZE` (50) entries for `leaderboardPage`. If a full page of 50 rows is returned, it performs a second lightweight probe (`pageNumber: leaderboardPage + 1, pageSize: 1`) to set `leaderboardHasNext` without requesting 51 rows (since the RPC caps `page_size` at 50).
- **Async cleanup:** `useEffect` hooks for quiz loading, `fetchHumanStats`, and `fetchLeaderboard` use `cancelled` flags to avoid setting state after unmount or screen changes; `Game.tsx` also clears all transition/feedback timeouts and `requestAnimationFrame` handles on unmount.

### 3.4. Validation and Error Handling
- **Quiz load errors:** HTTP errors or `validateQuizzes` exceptions populate `loadError` and render a recovery message pointing to `web/public/data/app_quizzes.json`.
- **Missing question guard:** If `gameQuizzes[currentIndex]` is undefined, a fallback card renders a **Restart game** button.
- **Display name validation:** `validateDisplayName` trims input, rejects blank strings, rejects lengths `> 3`, and rejects internal whitespace (`/\s/`). The UI also uses `maxLength={3}` and a two-step **Confirm** / **Edit** flow before enabling **Submit score**.
- **Supabase degradation:** When Supabase is unconfigured or unreachable, `submitAttempt` surfaces `"Score contributions are not available in this environment."` or `"Submission failed. Check your connection and try again."`, `fetchHumanStats` returns `null` (rendering `"Unavailable"` in the comparison table), and `CommunityLeaderboard` either hides (`"unconfigured"`) or displays an inline connection error (`"error"`).

---

## 4. Integration with the Modelling Work

### 4.1. Relationship to Headline Classification and Evaluation
The application is a consumer of the project's offline evaluation outputs rather than a host for ML models. **No machine learning models are integrated into or executed by the web application.** Instead:
- `web/src/data/model_results.json` stores fixed test-set accuracy figures for 12 models/baselines.
- `MODEL_EXPLANATIONS` in `web/src/components/Game.tsx` provides static, human-readable descriptions of those 12 approaches (and notes that all models except OpenAI and Anthropic were trained specifically for the task).

### 4.2. Relationship Between Quiz Data, Predictions, and Evaluation Results
- **Shared test set:** `web/public/data/app_quizzes.json` contains 67 quizzes whose dates match the 67 quizzes in `data/test_set.json` in the same order. Unlike `data/test_set.json` (which stores only `date`, `headlines`, and `answer`), `app_quizzes.json` retains `_id`, `source_url`, and per-headline `url`s for the interactive UI.
- **Fixed benchmark values in `web/src/data/model_results.json`:**
  - Random baseline: `0.2455`
  - TF-IDF + Logistic Regression: `0.4328`
  - MiniLM embeddings + Logistic Regression: `0.4776`
  - MiniLM embeddings + Multilayer Perceptron: `0.4627`
  - DistilBERT headline-level classifier: `0.4627`
  - DistilBERT quiz-level concatenated classifier: `0.2836`
  - DistilBERT quiz-level shared scorer: `0.4925`
  - Llama 3.2 3B + QLoRA: `0.5672`
  - Claude Haiku 4.5: `0.597`
  - GPT-5 nano: `0.403`
  - Claude Fable 5.1: `0.8806`
  - GPT-6 Astra: `0.8806`
- **Comparison caveats in UI:** The results screen explicitly states that the comparison is indicative rather than like-for-like: models were evaluated once across all 67 test-set quizzes, whereas a player's score may be based on a shorter randomly ordered subset (`10..67` questions), and the human average is a micro-average across reviewed, contributed attempts.

### 4.3. Evaluated Separately (Not Integrated into the Application)
The following components of the modelling/evaluation work (documented in `notebooks/` and `docs/technical_report.md`) are **not** integrated into the web application:
- Per-quiz model predictions (`data/predictions_*.csv`).
- Model confidence / probability distributions and confidence-vs-correctness analysis.
- Inter-model agreement and difficult-example analysis.
- The majority-position baseline (only the random baseline is included in `model_results.json`).
- Model explainability outputs (listed under Future Extensions in `docs/project_spec.md`).

---

## 5. User Interface and Experience

### 5.1. Main Screens and Components
- **Visual design (`globals.css`, `layout.tsx`, `Game.tsx`):** Uses a warm editorial palette (`#FAF7F0` cream background, `#18283D` navy text/primary actions, `#C6534B` terracotta accent/incorrect state, `#6B9C82` / `#DCEBE3` sage green correct state, `#E5DFD5` warm borders) and pairs `Source Serif 4` (headings and headlines) with `Geist` (UI controls and body copy).
- **Layout:** Every screen renders inside a centered `max-w-3xl` rounded white card (`rounded-2xl border border-[#E5DFD5] bg-white p-6 shadow-sm sm:p-8`) within a full-height `#FAF7F0` `<main>`.

### 5.2. Interaction and Animation Design
- **Screen transitions (`navigateWithTransition`):** Fades the card out (`140ms`), executes the state update and `window.scrollTo(0, 0)`, then fades back in (`180ms`).
- **Question transitions (`advanceToNextQuestion` + `useIsomorphicLayoutEffect`):** Locks the question container's pixel height, fades the question out (`70ms`), swaps `currentIndex`, measures the new inner height on `requestAnimationFrame`, and animates `height` over `220ms` before clearing inline styles.
- **Source-link expansion:** Each headline's link container stays mounted and animates from `grid-rows-[0fr]` to `grid-rows-[1fr]` (`300ms ease-out`) with an opacity transition when `isAnswered` becomes `true`, smoothly pushing the feedback banner and action buttons downward.

### 5.3. Responsive Behaviour and Accessibility
- **Responsive layout:** Uses `px-4 py-10`, responsive padding (`p-6 sm:p-8`), responsive headline font sizing (`text-base sm:text-lg`), `flex-wrap` button groups, `grid-cols-2 sm:grid-cols-3` for the share menu, and `overflow-x-auto` wrappers around both the model-comparison and leaderboard tables.
- **Reduced motion:** Respects `prefers-reduced-motion: reduce` both in CSS (`motion-reduce:transition-none`, `.animate-fade-in { animation: none; }`) and in JavaScript (`window.matchMedia("(prefers-reduced-motion: reduce)").matches` skips fade/height timers in `navigateWithTransition` and `advanceToNextQuestion`).
- **Keyboard and screen-reader accessibility:**
  - Collapsed source links use the HTML `inert={!isAnswered}` attribute so they cannot be focused or activated before an answer is chosen.
  - Progress bar uses `role="progressbar"` with `aria-label`, `aria-valuenow`, `aria-valuemin`, and `aria-valuemax`.
  - Headline buttons use `aria-pressed={selectedAnswer === index}`.
  - Answer feedback and clipboard copy status use `aria-live="polite"` (and `role="status"` for share feedback).
  - Share menu toggle uses `aria-expanded` and `aria-controls="share-menu"`.
  - Interactive controls include `focus-visible:ring-2 focus-visible:ring-[#18283D]`.
  - Correctness is communicated via both colour and explicit text (`"Correct — you spotted the lie!"` / `"Incorrect — try the next one"`, plus `"GIF"` vs `"Source article"` labels).

### 5.4. Secondary Features
- **Social sharing:** On the `submit` screen, players can share a pre-formatted score message (`I scored X/Y playing Three Headlines and a Lie. Think you can beat me?`) via LinkedIn, Facebook, X, Threads, WhatsApp, or copy the message and URL to the clipboard via `navigator.clipboard.writeText`.
- **Standalone leaderboard access:** Players can inspect the community leaderboard from the start screen without playing a game.
- **Collapsible project background:** The start screen includes a `<details>` block ("About this project") so introductory context does not push the primary "Start game" action down the page.

---

## 6. Current Implementation Status

### 6.1. Implemented and Working
- Complete client-side quiz gameplay loop (67 quizzes, shuffle without replacement, 10-question minimum finish threshold, full 67-question completion, immediate feedback, GIF/source-article link reveal).
- Model benchmark comparison table and "What are these models?" reference view for 12 models/baselines.
- Optional Supabase score submission (anonymous or 1–3 char initials leaderboard opt-in), duplicate-attempt prevention (`attempt_id` + Postgres `23505` handling), moderation-gated aggregate human average (`get_human_stats`), and paginated community leaderboard (`get_leaderboard` + `CommunityLeaderboard.tsx`).
- Social sharing menu and clipboard copy.
- Graceful offline/unconfigured fallback when Supabase environment variables are absent.

### 6.2. Incomplete or Not Implemented
- **Browser E2E tests and CI:** `web/e2e/`, `web/tests/`, and `.github/workflows/` exist as empty directories; no Playwright/browser E2E tests or GitHub Actions CI workflows are present in the repository.
- **Unused scaffold directory:** `web/src/types/` is empty (types are co-located in `web/src/lib/game.ts` and `web/src/lib/scoring.ts`).
- **Future extensions from `docs/project_spec.md`:** Model confidence/explainability visualisations and per-user persistent history across sessions are not implemented.
- **Unused quiz field:** `source_url` (the Morning Brew issue URL on each `Quiz`) is validated in `validateQuizzes` but not displayed in the UI.

### 6.3. Known Limitations and Technical Compromises
- **Inspectable answer key:** Because `app_quizzes.json` is downloaded by the browser as a static asset, the `answer` field is inspectable in browser dev tools. This is an accepted MVP limitation.
- **Self-reported scores and manual moderation:** Without authentication or server-side quiz verification, score submissions rely on client-reported counts (`questions_answered`, `correct_count`) and manual moderation in Supabase Studio (`pending` -> `approved`/`rejected`).
- **Share URL vs. metadata URL mismatch:** `web/src/app/layout.tsx` sets `metadataBase` and `openGraph.url` to `https://fake-headline-predictor.vercel.app`, whereas `Game.tsx` (line 808) sets `shareUrl` to `"https://three-headlines-and-a-lie.vercel.app/"`.
- **Single-component concentration:** As documented in `docs/code_review/stage1-architecture-review.md`, `Game.tsx` (1,407 lines) holds all screen renders, transition timers, and Supabase orchestration in one file, and `showModels` is a boolean orthogonal to `screen` (returning to `"results"` via `setShowModels(false)`). `fetchLeaderboard` in `web/src/lib/scoring.ts` also retains a positional-argument overload only exercised in unit tests.

### 6.4. Testing and Deployment Status
Checks executed against the current codebase in `web/`:
- **Unit tests (`npm test` / `vitest run`):** Passed — 2 test files (`src/lib/__tests__/game.test.ts` with 18 tests; `src/lib/__tests__/scoring.test.ts` with 24 tests), 42/42 tests passing. Note that `scoring.test.ts` mocks `../supabase` rather than hitting a live Supabase instance.
- **Linting (`npm run lint` / `eslint`):** Passed with 0 errors/warnings.
- **Type checking (`npx tsc --noEmit`):** Passed with 0 errors.
- **Static export / deployment:** `web/next.config.ts` is configured with `output: "export"`, `web/out/` exists from an earlier build, and `web/.env.local` is present locally. `npm run build` was not re-run during this read-only inspection.

---

## 7. Important Development Decisions

Evidence from `docs/tasks/`, `docs/code_review/stage1-architecture-review.md`, `supabase/migrations/`, and Git history highlights the following key decisions shaping the current application:

1. **Static Export Configuration (`59d0830`, `docs/tasks/SCAFFOLD.md`):**
   - `output: "export"` was configured in `web/next.config.ts`, and Next.js 16's default `partialPrefetching` and `cacheComponents` options were removed because Partial Pre-Rendering requires a server runtime incompatible with static export.
2. **Decoupling Frontend Data from the ML Pipeline (`0416fe7`, `74e56d4`):**
   - Quiz data (`web/public/data/app_quizzes.json`) and benchmark accuracies (`web/src/data/model_results.json`) are stored as frontend-owned assets so the web app never reads the ignored root `data/` or `models/` directories.
3. **Preserving Headline Order Within Quizzes (`AGENTS.md`, `74e56d4`):**
   - Only the sequence of quizzes is shuffled between games (`shuffleQuizzes`); the four headlines within each quiz keep their original order to stay consistent with the dataset and evaluation setup.
4. **Pure CSS/React Transitions Over Animation Libraries (`docs/tasks/UI.md`):**
   - Source-link reveal (`grid-template-rows: 0fr -> 1fr`), screen fades, and height animations were implemented with Tailwind CSS transitions, `inert`, and `useIsomorphicLayoutEffect` rather than adding an external animation library.
5. **Addition of Optional Persistent Scoring via Supabase (`af27f93`, `0bc985c`, `eceb58d`):**
   - Beyond the initial stateless MVP, persistent scoring and a community leaderboard were added on `feature-persistent-scoring` using Supabase with a `pending` moderation default, RLS insert-only policies, and graceful `null`-client fallback (`web/src/lib/supabase.ts`) so gameplay never depends on Supabase availability.
6. **Hardening Leaderboard Read Access (`0002_leaderboard_read_hardening.sql`):**
   - The initial `public.leaderboard` view from migration `0001` was dropped in migration `0002` and replaced with the `SECURITY DEFINER` RPC `get_leaderboard(page_number, page_size)` so internal `id` UUIDs and `created_at` timestamps are not exposed to public clients.
7. **Removal of Client-Side Leaderboard Page Cache (`5413f73`, `docs/code_review/stage1-architecture-review.md`):**
   - Following Stage 1 code review (Finding 4), `leaderboardFetchedPagesRef` was removed from `Game.tsx` so navigating between leaderboard pages always fetches fresh data matching the active page rather than briefly displaying stale entries.
