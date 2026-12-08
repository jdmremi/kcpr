# AGENTS.md — KCPR Recommender Implementation Handoff

## Mission

Implement Carter Spreen's contribution to The Experience's DATA 3301 final project: an interactive content-based recommender for songs collected from Cal Poly's KCPR radio station. The group report and code are due December 10, 2026. Favor an end-to-end working, explainable notebook over additional sophistication. The owner will need to independently explain the code and statistical reasoning at the group oral demo.

Read `SPEC.md` first. It is the functional and mathematical specification. This document describes agent workflow, implementation priorities, tests, and collaboration constraints. The user and ChatGPT agreed on the main design in a preliminary conversation; suggested defaults and unspecified storage/layout details are provisional. Do not reopen settled decisions unnecessarily.

## First actions in the actual repository

- Inspect the repository root, existing `AGENTS.md` files and team conventions, git status/current branch, notebook structure, data locations, dependency declarations and existing cleaning/EDA code. Preserve teammates' changes. Do not overwrite unrelated files, change data collection scripts, or alter git history. If an existing root AGENTS file contains group guidance, merge these scoped instructions rather than replacing it; follow narrower instructions as applicable.
- Locate `SPEC.md` (possibly in `docs/`) and the latest local `now_playing.csv`, `track_analysis.csv`, optional `track_metadata.csv`, `weather.csv`. The repository is private and data updates periodically. Do not assume public raw URLs work, upload private data or add credential handling. No external API is necessary for the recommender.
- Inspect actual data with pandas. Reproduce join cardinality, failures, feature parsing, identity conflicts and duplicate consistency checks described in the spec. Treat December 8 snapshot counts as context, never assertions for future data. Reuse teammates' preprocessing only where it meets the catalog contract; avoid disruptive shared refactors. Report current observations and any deviations.
- Determine a notebook location/name matching repository conventions. Proposed fallback: `notebooks/recommender.ipynb` or `recommender.ipynb` if the repo uses root notebooks. Prefer a self-contained notebook plus lightweight tests/helpers if justified by existing organization. Do not create an elaborate package, GUI app, server, or new project scaffold.
- Use the existing Python environment where possible: pandas, NumPy, scikit-learn, matplotlib (or course-consistent plotting), optional ipywidgets. Avoid heavy dependencies. Document required packages and compatible versions actually tested. Do not claim Colab/VS Code widget compatibility has been tested unless it has been.

## Implementation sequence

1. **Catalog:** load, validate, join, exclude ads/failed/ambiguous records, parse all audio features, deduplicate, report exclusion counts. Establish stable `track_id` and raw units. Inspect real data before writing cleaning assumptions.
2. **First vertical slice:** catalog-wide distance preprocessing → K-means → smoothed cluster preference scores → random and greedy selection without replacement → simple text interaction → record feedback and prediction. Verify first-like/first-dislike behavior. This is the smallest meaningful demo; get it working before expanding.
3. **Model and policy adapters:** add linear regression, KNN regression/classification, logistic regression, decision tree; add epsilon-greedy and stable softmax. Keep score/selection interfaces uniform. Adapt k to available training size; handle single-class/constant scores and cold start. Preserve true class predictions separately from expected scores.
4. **State/persistence:** explicit engine/session state, all three feedback labels, pending recommendation, unique session IDs, configuration, CSV/JSON history, autosave, resume, catalog-change validation. Never allow rated IDs back into candidates. Save enough metadata to reconstruct evaluations.
5. **Notebook interface:** standard ipywidgets, with explicit text fallback and same engine semantics. Start/resume/model/policy/rating/save/end controls. Provide a URL-encoded search link, not Spotify playback. Test callbacks and duplicate-submit protection. Keep configuration cell visible and easy to change.
6. **Analysis/evaluation:** data distributions/correlations, cluster size/centroid plots, inertia and silhouette, prequential prediction metrics, recommendation outcomes and learning curves. Add cross-validation for sufficiently labeled data, with guarded small-sample behavior. Record what was actually measured. Do not fabricate human feedback to populate results.
7. **Verification/handoff:** restart and run notebook preparation from a clean kernel. Exercise engine and text flow with a small test fixture; verify actual-data preprocessing and all selectable models/policies. Test persistence round trip, document real validation results and any untested frontend behavior. Leave the user with concise demo instructions and remaining work, including collection of actual ratings.

Do not spend time on stretch goals until core works. If deadline pressure requires deferring an item, identify the gap explicitly. Implement in small, reviewable changes, and prefer clear functions over unnecessary abstraction.

## Architecture and methodological constraints

- Four separable layers: cleaning, estimator-specific preprocessing, preference estimator, selection policy. Session orchestration, persistence, and UI should not redefine model logic. Both UIs use one engine. Suggested adapter responsibilities: fit/score, optional class predictions, policy selection, submit feedback. These are conceptual, not mandatory class names.
- Known-catalog unsupervised preprocessing is intentional. Fit scaler/encoder/KMeans on complete available feature catalog and cache transforms; supervised fitting uses labeled rows only. Do not accidentally refit a standard sklearn Pipeline's scaler on one labeled row. Document this transductive assumption. All recommendation candidates are known feature vectors, not future unseen catalogs.
- Use all eleven numeric audio features plus meaningful key/mode representation as specified. Keep `camelot` redundant and genre optional. Drop problematic rows rather than complex imputation/reconciliation. Never use artist, title, ID, time, or rating as numerical predictor. Keep raw units for displays/EDA.
- No ridge or kernel regression: the owner explicitly excluded these because they were not taught. K-means replaces the earlier kernel cold start. Ordinary LinearRegression, KNeighborsRegressor, KNeighborsClassifier, LogisticRegression, DecisionTreeClassifier and K-means cluster scoring are the core. K-means is unsupervised; preference scores come from ratings in its clusters. No need to refit it after every rating.
- Feedback is -1/0/+1; neutral is a valid rating, not a skip. Do not infer a motive or ask the user to disambiguate. Scores are expected preference for classifiers, clipped regression predictions, or smoothed cluster averages, not calibrated like probabilities.
- After the configurable threshold (default 1), try the chosen model and use cluster fallback for insufficient or noninformative feedback. All neutral/constant scores can only yield random choices. Random tie-breaking avoids catalog ordering bias; epsilon-greedy and softmax operate on unrated candidates only. Use stable seeded RNG and correct probability logging. Distinguish requested and actual model/policy.
- Prediction and selection precede feedback. Never refit before logging/evaluating the prediction that elicited the current rating. Do not retrospectively compute historical scores with a later model. Prequential results describe observed interactions; adaptive feedback is not an independent test sample. No unsupported claims that the system beats random.

## Testing checklist

Use compact deterministic tests/fixtures, including assertions in a notebook test section or a small separate test file if appropriate. Synthetic inputs are for correctness checks, not user-study results.

| Area | Required cases |
|---|---|
| Catalog | unique/non-null IDs; validated join; ads and failed IDs removed; zeros retained; malformed duration/loudness removed; enharmonic keys normalized; ambiguous/duplicate tracks handled; all predictors finite |
| Preprocessing | consistent train/candidate column ordering; catalog-wide fit; constant numeric columns safe; no rating leakage; distance and tree transforms appropriate |
| Cluster scoring | no ratings ⇒ zeros; single like/dislike ⇒ ±0.5 for alpha=1; neutral ⇒ denominator only; unseen clusters zero; updated scores after further ratings |
| Model adapters | no ratings; one rating; one class; two distinct classes without all three present; three classes; k larger than n; finite bounded scores; class probability mapping by `classes_` |
| Policies | one candidate; tied scores; epsilon=0/1; uniform random; extreme positive softmax temperature settings without overflow; invalid parameters rejected; marginal probabilities correct |
| Engine | each rated track excluded across all policies; neutral excluded; duplicate feedback rejected; pending recommendation handled; exhausted catalog cleanly ends; model/policy switches preserve ratings |
| Persistence | start doesn't overwrite; save/resume round trip; previous IDs excluded even if current catalog changes; config restored; invalid/corrupt history diagnosed; old predictions unchanged |
| Metrics | empty session safe; missing predictions excluded; known RMSE/mean reward fixture; classifier-only confusion matrix with absent classes; CV skipped when insufficient counts |
| Interface | widget callbacks use engine, not duplicate logic; text fallback usable without ipywidgets; no automatic blocking on Run All; rerun cells safely |

Run noninteractive notebook preparation with an actual kernel if available (e.g. nbclient); do not trigger an input loop in automated execution. Test all policies and models using the actual data and a few deterministic fixture ratings if feasible, clearly labeled as tests. Verify that evaluation cells handle empty history. Do not report a GUI as tested based solely on an import succeeding.

## Coding style and academic requirements

Prefer pandas/NumPy/scikit-learn idioms familiar from the course, explicit variable names, modest functions with docstrings, predictable random seeds and descriptive validation errors. Keep data flow and shapes easy to inspect. Explain why operations are performed in accompanying Markdown cells; include the key equations in the spec in the notebook. Make plots readable, labeled and honest about data source and sample size. No secret dependencies on global notebook state beyond deliberately maintained session/config objects. Avoid changing global pandas/sklearn configuration without reason.

The syllabus permits generative AI assistance on take-home projects only with explicit disclosure in reports and comments on AI-assisted code cells or blocks. Add an honest AI-assistance comment to assisted cells (e.g., `# AI assistance: OpenAI ChatGPT/Codex assisted with this implementation; reviewed by the author` only claim review after it occurs). Include a notebook disclosure note and remind the owner to disclose assistance in the group report. Do not generate personal reflections or participate in the final oral exam. Help the owner understand how the code works instead of obscuring decisions behind abstractions.

Do not commit private session logs, credentials, unnecessary data snapshots or huge generated outputs by default. Follow existing gitignore/team conventions. Do not modify unrelated analysis, delete existing user work, or commit/push unless requested. Communicate any assumptions, tests not run, changes from spec, and remaining blockers.

## Scope boundaries and proposed defaults

See `SPEC.md` for exact formulas and initial parameters. Proposed default: logistic regression, cluster cold start, 10 clusters, alpha=1, minimum initial ratings=1, epsilon-greedy with epsilon=0.2, temperature=0.1, seed=42; all tunable. The snapshot showed enough candidate songs; the real bottleneck is human feedback. Keep advanced genre encoding, hierarchical clustering, simulations, exhaustive tuning and diversity optimization as stretch goals. Popularity prediction as a standalone regression question is not this component and ownership is unknown; do not implement it unless separately requested. Popularity is included as a recommender feature.

The repository itself was not inspected during preliminary ChatGPT design. Exact paths, teammate conventions, actual software versions, and the latest dataset schema must be verified here. No application code was produced by the handoff; implement and validate before claiming completion.
