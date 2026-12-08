# AGENTS.md — KCPR DATA 3301 notebooks

## Scope

Carter Spreen's contribution to The Experience's DATA 3301 final project consists of [the interactive song recommender](notebooks/recommender.ipynb) and [the musical-key prediction notebook](notebooks/musical-key.ipynb). The group report and code are due December 10, 2026. Read [the specification](docs/SPEC.md) first. Favor short, explainable data science cells the owner can follow at the oral demo.

## Working in this repository

- Check the current branch, git status, local data, and applicable instructions before editing. Preserve teammates' work, the collection scripts and CI, and existing session files. Use local refs such as `origin/main`, `origin/remi`, `origin/madi`, and `origin/Colin` to review team conventions without switching branches. Do not commit or push unless requested.
- Keep the two notebooks self-contained. Their visible data prep should agree. Follow the team flow from `track_history` and `track_analysis` through timestamp conversion, filtering, column selection, event merge, and a deduplicated `songs` table. Use the contract in the spec for formats and identity checks. Recompute counts from the current inputs.
- Put comments on their own lines directly above the code block they explain. In assisted cells, the opening comment can acknowledge AI assistance and explain the block on the same comment line.
- Prefer the project's Nix shell and `environment.yml`. Use pandas, NumPy, and scikit-learn. Altair is available for course-style charts, and the recommender player uses ipywidgets. Both notebooks can run on local data or the clone's local `origin/data` ref without credentials or external API calls.
- Use the examples in `data-fall-2026` for layout and functions. Labs 3–5 and the author's project exploration cover DataFrame inspection, scaling, one-hot encoding, and neighbors. Labs 6–7 and DS13–DS18 cover stratified splits, pipelines, cross-validation, classification, and labeled confusion matrices. Lab 8 and DS19 cover K-means and cluster summaries. Keep model fitting and prediction visible. Keep the recommender player and persistence separate from these cells.

## Methodological boundaries

- **Recommender:** Fit the standardizer, one-hot encoder, and K-means on the full known catalog. Train preferences from prior matched ratings only, with neutral as a real rating. Keep weighted KNN regression, cluster scoring, and logistic regression with a single greedy rule and seeded random tie-breaking. Every rated ID stays out of the candidate set. Preserve previous scores and compatible saved histories. Use the existing widget player and its save/load behavior.
- **Musical key:** The label is normalized tonic plus major/minor mode. Use the eleven numeric features. Keep key, mode, Camelot, identifiers, timestamps, and display fields out of the predictors. Deduplicate by song before the split. Keep model selection and preprocessing within the training folds. Choose the feature-based model by cross-validated macro F1 and compare it with a majority-class baseline on a held-out set.
- Treat historical metrics as observations from a particular snapshot or listening session. Recommender ratings come from adaptive suggestions. Musical-key labels come from SoundNet, and the split is at song level. Keep future ratings and held-out labels out of the fits. Do not fabricate listener feedback.

## Verification and disclosure

- Run `python -m unittest discover -s tests -v` in the project environment. Exercise the composite event join, deduplication, feature order, score alignment, and recommender save/load when touching those areas. Include the case where loading a damaged save must preserve the active session. Compare the catalog from each notebook using the same printed data source.
- Execute affected notebooks from a clean kernel. For musical key, check that training and test track IDs are disjoint and that the confusion matrix covers the test set. For the recommender, check empty-session behavior, saved-session compatibility, and that rated tracks stay excluded. Distinguish callback tests from frontend rendering tests.
- Keep AI assistance comments in assisted code cells and an honest disclosure in each notebook. Remind the owner to disclose assistance in the group report. Do not write personal reflections or participate in the oral exam.
- New session folders are ignored by Git. One previously committed session is tracked. Use temporary directories for tests and preserve existing listener files. Keep private logs, copied data snapshots, credentials, and large generated outputs out of commits. Update the specification if project behavior or methodology changes.
