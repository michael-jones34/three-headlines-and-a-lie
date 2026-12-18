# Three Headlines and a Lie

Can a machine spot the fake headline? This project takes the Morning Brew quiz *Three Headlines and a Lie*, where players see four unusual news headlines and must pick the one that has been made up, and tests a range of ML models on it, from TF-IDF classifiers to fine-tuned transformers and frontier LLMs. It also includes a web app where you can play the game and compare your score against the models.

**Play the game: [three-headlines-and-a-lie.vercel.app](https://three-headlines-and-a-lie.vercel.app/)**  
**Full write-up: [Technical report](docs/technical_report/technical_report.md)**

This is a portfolio project covering the full ML lifecycle: data collection and cleaning, model training and evaluation, and deployment in a user-facing application.

<p>
  <img src="docs/technical_report/figures/landing_page.png" width="32%" alt="Landing page">
  <img src="docs/technical_report/figures/question_after_answering.png" width="32%" alt="A question after answering">
  <img src="docs/technical_report/figures/results_screen.png" width="32%" alt="Results screen comparing the player with the models">
</p>

## Results

Models were scored on **quiz-level accuracy**: the share of quizzes in a held-out test set of 67 where the model picked the fabricated headline. Picking at random gives about 25%. The 95% intervals are Wilson score intervals and show how much uncertainty a test set this small leaves.

| Approach | Model | Test accuracy | 95% CI |
|---|---|:---:|:---:|
| Baseline | Uniform random | 24.55% | N/A |
| Baseline | Majority position | 28.36% | 18.97–40.09% |
| Logistic regression | TF-IDF + LR | 43.28% | 32.10–55.19% |
| Logistic regression | MiniLM embeddings + LR | 47.76% | 36.25–59.51% |
| Neural network | MiniLM embeddings + MLP | 46.27% | 34.86–58.08% |
| Encoder transformer | DistilBERT (headline-level) | 46.27% | 34.86–58.08% |
| Encoder transformer | DistilBERT (concatenated headlines) | 28.36% | 18.97–40.09% |
| Encoder transformer | DistilBERT (shared scorer) | 49.25% | 37.65–60.94% |
| Decoder transformer | Llama 3.2 3B + QLoRA | 56.72% | 44.81–67.90% |
| Frontier LLM | GPT-5 nano | 40.30% | 29.39–52.26% |
| Frontier LLM | Claude Haiku 4.5 | 59.70% | 47.74–70.61% |
| Frontier LLM | GPT-6 Astra | 88.06% | 78.17–93.82% |
| Frontier LLM | Claude Fable 5.1 | 88.06% | 78.17–93.82% |

**Main findings**

- Most models beat random guessing, even TF-IDF + LR, so the quiz contains patterns that models can pick up. The exception is DistilBERT (concatenated), which mostly learned to favour certain answer positions.
- Among the task-specific models, the differences are small compared with the uncertainty. Their intervals overlap heavily, so I would not rank them with any confidence.
- GPT-6 Astra and Claude Fable 5.1 scored highest, but their accuracy fell to 2/7 and 3/7 on the seven quizzes published after their stated training cut-offs. The sample is tiny, but it suggests some of their score may come from having seen the headlines before.

It should be noted that maximising the score was never the main goal of the project. Instead, it was about investigating the problem and building a complete solution around it. For a pure score-chaser, the practical shortcut would likely be a web search for the headlines, although I did not test this directly. Retrieval-based approaches could be a natural extension, and the report's [extensions section](docs/technical_report/technical_report.md#6-potential-extensions) lists others.

## The app

A static Next.js app where players answer at least 10 of the 67 test-set quizzes, see how they compare with the 12 models, and can optionally submit their score to a community leaderboard. Submissions are stored in Supabase and held for manual approval before they appear.

## Approach in brief

- **Data.** I scraped the Morning Brew newsletter archive to build a dataset of 337 quizzes, then validated it and corrected a number of extraction defects found late in the process. Details in [section 2](docs/technical_report/technical_report.md#2-data-acquisition-and-preparation).
- **Models.** Every model was evaluated on the same quiz-level test set, split before any headline-level processing to avoid leakage between train and test. Details in [section 3](docs/technical_report/technical_report.md#3-modelling-methodology), with analysis of agreement, confidence and calibration in section 4.
- **Application.** The app runs entirely in the browser with static quiz data and the benchmark results bundled in, so no model is hosted. Details in [section 5](docs/technical_report/technical_report.md#5-application).

Python (scikit-learn, sentence-transformers, PyTorch, Hugging Face PEFT/TRL, Firecrawl) for the data and modelling work; Next.js, React, TypeScript, Tailwind CSS, Supabase and Vercel for the app. The app was built with AI coding assistants (Claude and Gemini via the Antigravity CLI), as described in the report.

## Limitations

- The dataset is small (337 quizzes, 67 in the test set), so one quiz moves a model's accuracy by about 1.5 percentage points.
- The test set is spread across the full date range rather than being genuinely future data, so the results say little about how the models would do on new quizzes.
- Pretrained models were not evaluated before fine-tuning, so the gain from fine-tuning cannot be separated from what the models already knew.
- Each frontier LLM was evaluated once, and possible familiarity with the headlines (see above) is not ruled out.
- The models may be using dataset quirks rather than real signs of fabrication. One example is the phrase "New study finds", which tended to start fabricated headlines in the training data.
- The ingestion script relied on the Morning Brew archive API as it was when I collected the data. The API has since changed, so the script no longer works as written.

The full discussion is in [section 4.5 of the report](docs/technical_report/technical_report.md#45-discussion-and-limitations).

## Repository structure

```
notebooks/   Data exploration and validation, plus one notebook per modelling approach
scripts/     ingest.py (Firecrawl-based archive ingestion) and a small exploratory Playwright script
web/         Next.js application; the 67 quizzes are in public/data/app_quizzes.json
supabase/    SQL migrations for score submissions and the leaderboard
docs/        Technical report (with figures), project spec, task specs and code review
AGENTS.md    Instructions for the AI coding assistants used during development
```

The full 337-quiz dataset is not included in the repository. Only the 67-quiz test set used by the app is.

## Credits

Based on the *Three Headlines and a Lie* quiz from [Morning Brew](https://www.morningbrew.com/). This project is independent and is not affiliated with or endorsed by Morning Brew.

By Michael Jones ([LinkedIn](https://www.linkedin.com/in/michaeljones24/))