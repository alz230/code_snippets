# CLAUDE.md - AI Assistant Guide for code_snippets

## Project Overview

This repository contains educational R Markdown notebooks focused on actuarial science and claims reserving methodologies. The notebooks are designed as literate programming documents that combine code, statistical analysis, and detailed explanations for learning LASSO and GLM-based claims reserving techniques.

**Author:** Grainne McGuire
**License:** GNU General Public License v3
**Domain:** Actuarial Science / Insurance Claims Reserving

## Repository Structure

```
code_snippets/
├── CLAUDE.md               # This file - AI assistant instructions
├── README.md               # Brief repository description
├── LICENSE                  # GPLv3
├── .gitignore              # R/RStudio-specific ignores
├── R/                      # R Markdown notebooks
│   ├── 2019-05-31-self-assembling-claim-reserving-models.Rmd
│   └── 2019-11-07-traditional-style-reserving-using-glms.Rmd
└── data/                   # Data files
    └── glms_meyershi.csv   # Workers compensation claims data (Meyers & Shi)
```

## Key Files

### R/2019-05-31-self-assembling-claim-reserving-models.Rmd (~748 lines)
- LASSO regression for automated claims reserving model selection
- Synthetic data generation with accident, development, and calendar period effects
- Linear spline basis functions (ramp functions, heaviside interactions)
- Cross-validation for regularization parameter tuning
- Comparison with chain ladder method
- **Dependencies:** `glmnet`, `ggplot2`

### R/2019-11-07-traditional-style-reserving-using-glms.Rmd (~850 lines)
- GLM-based claims reserving using CAS Monograph methodology
- Uses real-world Meyers and Shi workers compensation data
- Cross-classification models and factor-level analysis
- Data visualization and exploratory analysis
- **Dependencies:** `here`, `data.table`, `ggplot2`, `viridis`, `cowplot`, `magrittr`, `knitr`

### data/glms_meyershi.csv
- 10x10 triangular claims data (56 rows)
- Columns: acc_year, dev_year, cumulative payments, incremental payments
- Source: New Jersey Manufacturers Group (Meyers & Shi 2011 database)

## Language and Conventions

- **Language:** R (via R Markdown `.Rmd` format)
- **Style:** Base R preferred with minimal external dependencies
- **Naming:** snake_case for variables and functions
- **Documentation:** Inline code comments and surrounding markdown narrative
- **Reproducibility:** Random seeds set explicitly; session info included at end of notebooks
- **Functions:** Custom helper functions defined inline (e.g., `GetScaling`, `GetRamps`, `GetInts`, `GraphModelVals`)
- **Performance:** Memory pre-allocation used for loops over large matrices

## Development Environment

- **No formal build system** - notebooks are rendered via `knitr`/R Markdown
- **No CI/CD** - no automated testing or deployment pipelines
- **No package management** - dependencies installed manually via `install.packages()`
- **No linting/formatting** - standard R conventions followed manually
- **Execution:** Run interactively in RStudio, or render via `rmarkdown::render()`

## How to Run

1. Open an `.Rmd` file in RStudio
2. Install required R packages if not already present:
   ```r
   install.packages(c("glmnet", "ggplot2", "here", "data.table", "viridis", "cowplot", "magrittr", "knitr"))
   ```
3. Knit the document (Ctrl+Shift+K in RStudio) or run chunks interactively
4. Output is HTML (ignored by `.gitignore`)

## .gitignore Coverage

The repository ignores: `.Rhistory`, `.RData`, `.Ruserdata`, `.Rproj.user/`, `*.tar.gz`, `*.Rcheck/`, `*_cache/`, `/cache/`, `*.utf8.md`, `*.knit.md`, `.httr-oauth`, `.Renviron`, `*.html`

---

## AI Assistant Workflow Guidelines

The following practices should be followed when working on this repository with AI coding assistants.

### Planning First

For any multi-step task, start by creating a plan before writing code:

- **Create a plan file** (`task_plan.md`) for complex tasks with 3+ steps
- Break work into phases with clear checkboxes for tracking
- Maintain a `findings.md` for research/discoveries and a `progress.md` for session logs
- **Principle:** Context window is volatile; the filesystem is persistent. Write important findings to disk.
- **The 2-Action Rule:** After every 2 view/research operations, save findings to a file
- **Log all errors** to prevent repeating failed approaches

### Verification

Always verify work before finalizing:

- After modifying R code, confirm it parses correctly (no syntax errors)
- If tests exist, run them. If not, verify logic by tracing through code manually
- For data transformations, validate with sample outputs
- For R Markdown changes, verify the document can still be knitted if possible
- State verification results explicitly rather than assuming correctness

### Making Changes

- Read files before modifying them - never propose blind changes
- Preserve the educational narrative style of the R Markdown documents
- Keep inline comments consistent with the existing explanatory style
- Maintain the author's coding conventions (base R preference, snake_case, explicit seeds)
- Do not introduce unnecessary dependencies
- Keep solutions minimal - avoid over-engineering for this simple repository

### Custom Commands and Skills

For repeated workflows, create reusable commands in `.claude/commands/`:

- Turn any task done more than once into a slash command
- Check commands into git so they are shared and versioned
- Example areas: commit workflows, code review checklists, lint-and-test sequences

### Parallel Work

When tackling multiple independent changes:

- Use git worktrees for parallel sessions: `git worktree add .claude/worktrees/<name> origin/main`
- Keep each session focused on a single task
- Use subagents to offload independent exploration tasks

### Prompting Best Practices

| Situation | Approach |
|-----------|----------|
| Reviewing changes | "Grill me on these changes" before merging |
| Verifying behavior | "Prove to me this works" with concrete evidence |
| After a messy fix | "Scrap this and implement the elegant solution" |
| Learning the codebase | Generate ASCII diagrams or visual HTML presentations |

### CLAUDE.md Maintenance

- **Update this file** after every correction or workflow improvement
- Add new conventions as they emerge from code review
- Keep the file concise and actionable - avoid filler
- This file is checked into git and is a shared team resource
