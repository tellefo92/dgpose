# Working on dgpose

Use English for everything committed to Git, including documentation, code,
comments, tests, filenames, and commit messages. Use English for branch names
and pull requests as well.

Read the [requirements](docs/requirements.md), [architecture proposal](docs/architecture.md),
[validation plan](docs/validation.md), and [roadmap](docs/roadmap.md) before
making changes. Check the current branch and working tree. Preserve user work.

## Training files

- Do not collect, search for, or download training data. Only use files the
  user uploads directly to the agent for the specific training run.
- Keep training files and all derived samples outside Git. Do not publish,
  forward, or retain them for future runs. Reference uploads do not grant
  permission to train.
- Before training, verify that the agent can delete the uploaded training
  files and all working copies. If deletion cannot be guaranteed, stop and
  explain the limitation before using the files.
- Immediately when training ends, including on failure or cancellation,
  delete the training files, extracted frames, annotations, caches, and
  temporary copies for that run. Verify removal and report any failure.
  Never include file identifiers or sample details in Git.

## Before implementation

1. Identify the requirement, current phase, and claim to test. Define expected
   behavior, failure cases, metrics, and acceptance limits before choosing a solution.
2. Evaluate established approaches. Justify dependencies, assumptions, and
   thresholds. Separate physical quantities from empirical parameters.
   Never tailor behavior to individual recordings, people, filenames, or colors.
3. Prioritize correctness over processing time. Use the entire recording
   where useful. Keep changes small enough to verify independently.

## Before advancing

- Exercise expected behavior and failure modes. Verify video analysis against
  independent references as well as controlled tests. Inspect release, gaps,
  and worst cases. Successful export alone establishes file readability.
- Review your own diff for unit errors, timebase mistakes, unsupported
  assumptions, hidden fallbacks, and regressions. Fix defects and retest.
- Report commands, results, limitations, and untested cases. Follow the
  validation plan. Keep prototypes separate from default behavior.
- **Stop at unresolved failures or missing evidence.** Investigate within
  the current phase. State any concrete blocker. Do not advance or present
  unverified work as complete.

## Environment

Use `uv sync --locked` from the project root. Check `uv run --locked main --help`
after CLI changes. The phase 0 baseline has no tracked test suite. Verify
that the intended tests ran before reporting success.
