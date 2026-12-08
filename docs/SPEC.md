# KCPR Music Recommender — Project Specification

**Course:** DATA 3301, Introduction to Data Science, Cal Poly, Fall 2026  
**Group:** The Experience  
**Component owner:** Carter Spreen  
**Deliverable:** Interactive, reproducible Jupyter notebook  
**Project submission:** December 10, 2026

## 1. Objective and scope

Develop a content-based song recommender using the team's continuously collected KCPR radio data. Learn a listener's preferences from their own sequential feedback and recommend new songs from the known catalog. The research question is whether the system can learn to recommend songs that the listener enjoys. This implements the recommendation question from the group's execution plan (pp. 13–14), extended to three feedback categories.

The notebook must demonstrate course-aligned data wrangling, feature engineering, distance metrics, regression, classification, clustering, and model evaluation. It must be understandable enough for the owner to explain during an oral demonstration. Personalization should be possible after one informative rating. No external service or Spotify authentication is necessary; a search link is sufficient to locate a song.

### Core requirements

- Clean, deduplicated catalog built from the current repository data, not a hard-coded snapshot.
- All eleven numerical audio features; meaningful encoding of musical key and mode.
- Feedback values −1 (dislike), 0 (neutral), +1 (like). Do not impose a psychological interpretation of neutral; record the user's chosen response as supplied.
- Interchangeable preference estimators and recommendation policies, with configurable settings.
- K-means cluster-based preference estimation, including as the cold-start fallback.
- No repeated rated tracks within a session, including after resuming or changing models.
- Jupyter interface using standard ipywidgets with an explicitly selectable text fallback.
- Start, save, resume, change model/policy while retaining ratings, and end a session. Autosave by default.
- Honest sequential evaluation, plots, and a cross-validation facility when adequate data exists.

Stretch goals: hierarchical clustering, multi-hot genre features, simulated listeners, automated comparative experiments and hyperparameter search, explicit diversity optimization. No ridge regression or kernel regression. Do not pursue playback integration, collaborative filtering, neural networks, or a separate web application.

## 2. Data sources and cleaning

Use the repository's local copies of `now_playing.csv` and `track_analysis.csv`. `track_metadata.csv` is optional for genre extensions; `weather.csv` is unnecessary for this component. The private repository and data acquisition infrastructure belong to the team; this notebook should not alter them. Resolve file paths against the existing repository layout, with a configurable data directory. No network access is required for the core analysis.

### Snapshot observations (December 8, 2026; not invariants)

| File | Rows | Columns |
|---|---:|---:|
| now_playing.csv | 21602 | 19 |
| track_analysis.csv | 9848 | 17 |
| track_metadata.csv | 14692 | 23 |
| weather.csv | 21599 | 32 |

All four `request_id` columns were unique and non-null in this snapshot. Track analysis contained 183 failed records with missing IDs and placeholder zero values. The 9665 joined non-ad records with a non-null analysis ID represented 2456 unique SoundNet IDs before stricter identity checks. With casefolded, stripped broadcast artist/title pairs, 32 IDs mapped to multiple pairs and 15 pairs mapped to multiple IDs. All repeated IDs had identical key, mode and eleven numerical audio fields in this snapshot. These checks must be rerun on current data. Zero-valued audio characteristics can be legitimate. Observed ranges include tempo 53–222 BPM, energy 0–100, popularity 0–94. The audio scores in this CSV are generally 0–100, not the 0–1 described in parts of the execution plan.

### Catalog contract

1. Read the files and validate required columns, nullability and join cardinality. `request_id` is an event identifier, not a song ID. Join analysis to broadcast title/artist and `is_ad` on `request_id`, using one-to-one validation when valid. Avoid silently multiplying rows; diagnose or fail clearly on broken join assumptions. Log unmatched records.
2. Exclude advertisements, missing/blank IDs, titles or artists, failed analyses and malformed required features. Interpret `is_ad` explicitly if read as strings. Preserve legitimate zeros; check finite values, positive duration/tempo, scores in the source scale, recognized key/mode, and plausible loudness. Do not blindly cast malformed fields to valid values.
3. Parse analysis `duration` (observed `M:SS`) to seconds and `loudness` (observed e.g. `-9 dB`) to numeric dB. Avoid confusing the broadcast duration with analysis duration. Maintain meaningful raw units in the cleaned catalog.
4. Normalize artist/title for identity checks (at minimum whitespace normalization and casefold); normalize key aliases/enharmonic spellings and mode. Preserve original display strings. Use SoundNet `id` as stable `track_id` after validating it. Drop ambiguous ID-to-title/artist and title/artist-to-ID groups conservatively, unless a deterministic, justified reconciliation is documented. Drop conflicting feature records/groups rather than guessing. Deduplicate repeated broadcasts deterministically; keep one row per accepted ID and normalized artist/title pair. Reconcile if the latest schema differs, and document the actual rule and exclusion counts.
5. Report row counts through each cleaning stage, duplicate counts, missingness, exclusions and final catalog size. Assert unique identifiers and no missing or nonfinite required features. Do not hard-code observed counts. No identifiers, timestamps, artist/title or user feedback as model features.

Catalog minimum fields: `track_id`, `title`, `artist`, 11 numeric features in meaningful units, canonical key, mode. Optional metadata may be retained for display, not included in core estimators. `camelot` is redundant with key and mode; do not include independently. No genre requirement for the initial implementation.

## 3. Feature representation

Eleven numerical fields: `tempo`, `energy`, `danceability`, `happiness`, `acousticness`, `instrumentalness`, `liveness`, `speechiness`, `loudness` (dB), `duration` (seconds), `popularity`.

Use estimator-specific preprocessing, keeping cleaning independent. For KNN and K-means, standardize numerical fields with `StandardScaler` and encode musical key/mode without inventing ordinal distances. For logistic regression, scaling is recommended for regularization; ordinary linear regression may use the same standardized representation for consistency. Decision trees do not need numerical scaling; one-hot encoding of key/mode is a reasonable default.

Proposed default for distance and linear estimators: circle-of-fifths encoding of tonic pitch class. Map canonical pitch class to index `n` in this circle-of-fifths sequence:

`C, G, D, A, E, B, F#/Gb, C#/Db, G#/Ab, D#/Eb, A#/Bb, F`.

Use `(cos(2πn/12), sin(2πn/12))` and a binary major/minor mode indicator. This encodes tonic proximity, not full harmonic equivalence. Do not scale the sine/cosine coordinates independently in a way that distorts the intended circle. The resulting distance/linear representation has 14 columns. A configurable one-hot alternative is acceptable. Keep categorical feature groups and relative weights configurable if practical. Initially use unit weights in transformed coordinates; document that this does not imply equal aggregate group influence or remove feature correlations. If implementing mathematical distance weights `w_j`, multiply coordinates by `sqrt(w_j)` for Euclidean distance; do not confuse coordinate scaling with distance weights.

**Known-catalog (transductive) preprocessing:** fit unsupervised transforms, including scaling and categorical vocabularies, on the complete clean catalog once per configuration/snapshot. Fit supervised models only on rated songs. This is intentional: with one labeled song, estimating variances from labels alone is unhelpful, and all candidate feature vectors are known at recommendation time. Do not use future feedback in any prediction or evaluation. Ordinary inductive generalization to a new catalog would require separate training-only preprocessing; do not claim that this protocol measures that. Cache transformed catalog arrays by configuration and reuse them rather than refitting preprocessing on every rating. A standard Pipeline fitted solely on the rated subset would violate this catalog-wide preprocessing decision; use a separately fitted transformer plus estimator or an equivalent explicit design.

## 4. Preference estimation

Let `y` be the observed rating in {-1, 0, +1}. All estimators return one finite preference score in [-1, +1] per candidate, aligned with stable track IDs. This is a ranking signal, not necessarily a calibrated probability.

### Supervised models

| Selectable model | Implementation | Score |
|---|---|---|
| linear_regression | LinearRegression | prediction clipped to [-1,1] |
| knn_regression | KNeighborsRegressor | mean/weighted mean rating |
| knn_classification | KNeighborsClassifier | P(like) − P(dislike) |
| logistic_regression | LogisticRegression | P(like) − P(dislike) |
| decision_tree | DecisionTreeClassifier | P(like) − P(dislike) |

For classifiers, compute `predict_proba(X) @ estimator.classes_`; absent classes have probability zero for that fitted estimator. Do not assume fixed probability-column ordering or require all three classes before fitting. Use `predict()` for classification evaluation, not rounding the expected preference. Preserve raw regression predictions if useful for diagnostics; evaluate the actual clipped recommendation score consistently. Never present regression or cluster scores as probabilities.

Refit after each completed rating (or before the next prediction). For KNN, cap effective k at the number of training observations and log the actual value. Logistic regression requires two distinct classes. A one-class supervised estimator gives noninformative predictions even if technically fit-able. Use the cluster fallback when supervised training requirements are unmet or candidate scores are effectively constant; do not silently swallow unrelated code errors. If fallback scores are also constant, use random selection (or equivalently uniform tie handling). No signal can be inferred from all-neutral feedback alone.

### K-means model and fallback

Fit `KMeans` on standardized/encoded catalog features, independent of feedback. Cache cluster assignments per preprocessing and clustering configuration; no need to refit clustering after each rating. Let `c_i` denote the cluster of track `i`. K-means minimizes the sum of squared distances to assigned centroids.

For cluster `k`, let `L_k`, `D_k`, `N_k` count liked, disliked and neutral ratings, respectively. Score:

```
S_k = (L_k - D_k) / (L_k + D_k + N_k + alpha)
S(x_i) = S_{c_i}
```

`alpha > 0` is a configurable virtual-neutral count, default 1.0. Unrated clusters score zero; neutral ratings contribute to the denominator. With a single like, its cluster scores +0.5; with a dislike, −0.5; with neutral alone, all scores remain zero. This is empirical cluster-mean scoring with smoothing, not ridge/kernel regression or a supervised K-means algorithm. All songs in a cluster share a score; random tie-breaking provides novelty within that cluster. Cluster similarity may not imply preference similarity; test, do not assume success.

Make K-means directly selectable as `cluster_based` as well as fallback. Validate `1 <= n_clusters <= catalog size`, handle fewer distinct points gracefully and use explicit `random_state` and `n_init`. Plot inertia/elbow and silhouette for a small valid range of K; inspect cluster sizes/centroid profiles in interpretable feature units. Silhouette requires at least two distinct populated clusters and fewer clusters than samples. These diagnostics measure geometric clustering quality, not user satisfaction.

## 5. Candidate set and selection

At interaction t, catalog D is partitioned into rated L_t and unrated U_t. Only L_t trains supervised preference models; only U_t can be recommended. Exclude every previously rated ID, including neutral. Enforce this in the engine before any policy runs. Selection never receives rated tracks. Preserve exclusion across resumes and changes of estimator/policy. Catalog exhaustion terminates cleanly. A pending unrated recommendation is not a completed interaction: keep it pending until answered, and if resuming, present that same pending track rather than drawing another (proposed persistence detail).

Four selectable policies on candidate scores `S_i`:

- `random`: uniform probability 1/N, regardless of scores.
- `greedy`: uniform among maximizers (seeded random tie-break, with explicit numerical tolerance if used).
- `epsilon_greedy`: with probability epsilon select uniformly among all candidates; otherwise uniformly among score maximizers. Marginal probability for a chosen candidate is epsilon/N plus (1−epsilon)/M if it belongs to the M tied maximizers.
- `softmax`: probability proportional to exp(S_i/T), T > 0; subtract max score before exponentiation for stability. Reject invalid temperature or epsilon. Uniform when scores tie.

Use a seeded NumPy generator; log the actual policy/branch and marginal selection probability for the displayed track. Score and selection must occur before receiving its rating. A recommendation's novelty is a hard invariant; diversity beyond exact identity is not guaranteed by exploration.

Cold start: zero ratings or fewer than `MIN_INITIAL_RATINGS` ⇒ uniform random. At/above threshold try selected model, falling back to cluster scores if supervised model is uninformative or not fit-able. All-constant scores ⇒ uniform random. If the selected policy is explicitly random, recommendations remain uniform, but fit and record model predictions when available for evaluation. Do not invent a predictive score when no model was used.

## 6. Defaults and configuration

Defaults below are starting values, not tuned results. Keep them centralized, documented and configurable.

```python
RANDOM_SEED = 42
MODEL = "logistic_regression"
COLD_START_MODEL = "cluster_based"
MIN_INITIAL_RATINGS = 1
N_CLUSTERS = 10
CLUSTER_ALPHA = 1.0
SELECTION_POLICY = "epsilon_greedy"
EPSILON = 0.2
TEMPERATURE = 0.1
KNN_K = 5
KNN_METRIC = "euclidean"
KNN_WEIGHTS = "distance"
LOGISTIC_C = 1.0
TREE_MAX_DEPTH = 5
TREE_MIN_SAMPLES_LEAF = 2
INTERFACE = "auto"  # auto / widgets / text
AUTOSAVE = True
```

Use reasonable estimator defaults for other settings (e.g. adequate logistic max_iter); validate parameters and expose relevant settings in a notebook configuration cell. LogisticRegression's standard built-in regularization is acceptable; no separate ridge model. Model names may be implemented via factories/adapters. The user can explicitly select cluster_based to demonstrate the fallback behavior. Manual tuning is core; automated hyperparameter search is optional. No requirement to add additional estimators.

## 7. Session, storage and interface

Session state tracks configuration, feedback, history, current pending recommendation, and RNG state if exact reproducibility is supported. Engine operations conceptually include start/resume, recommend, submit_feedback, change_configuration, save, end. Keep state transitions independent of widgets and file I/O where possible. Validate ratings, reject duplicate submissions and enforce one outstanding recommendation. Configuration changes affect subsequent recommendations, not the prediction already shown for a pending song. Starting a new session must not overwrite an existing session.

Proposed layout (adapt to existing repository conventions):

```
sessions/<unique-session-id>/
    config.json
    feedback.csv
    history.csv
```

Feedback fields: `track_id`, `rating`, `timestamp`, `interaction_index`. History fields: `interaction_index`, `track_id`, display artist/title, `timestamp`, `rating`, `training_size_before`, requested model, actual model, requested and actual policy, selection branch, marginal selection probability, preference score (null if unavailable), predicted class and class probabilities (null unless applicable), effective parameters/config snapshot or reference. A full model artifact is unnecessary; refit from saved ratings. Store enough configuration/schema/catalog fingerprint and pending state to detect changes and avoid silently losing exclusion history. Save atomically where practical; validate feedback/history consistency on resume. An interrupted partial save should be diagnosed, not silently accepted. Use one history/feedback source of truth or derive one from the other if convenient; both files remain available to the user.

Resume should preserve all previously rated IDs even if they are absent from a newer catalog. Prefer resuming against the same snapshot; if changed, warn clearly, report unavailable tracks, and train only on matched IDs while preserving old history and exclusions. Do not silently reassociate a rating with a different track. Exact RNG continuation across a changed catalog is not promised. Retain previous configuration unless explicitly changed.

Use standard ipywidgets buttons, dropdowns, output containers, and labels. Show artist/title, recommendation number, rated and remaining counts, score if available, actual model/policy, a safely URL-encoded Spotify search link, and buttons for dislike/neutral/like, start/resume/save/end. Model/policy changes should be possible without discarding feedback. Keep UI concise and robust to repeated notebook cell execution; disable rating buttons during an update and detach obsolete handlers. Text fallback uses `input()`/`print()` with equivalent operations and validated commands. `auto` can try import/display widgets but cannot reliably guarantee frontend rendering; document how to force text mode. Colab storage is ephemeral unless a persistent directory is chosen or session files are exported. Do not require Google Drive or credentials.

## 8. Evaluation and analysis

### Predictive performance

Use prequential evaluation: predict the displayed song with prior feedback only, record the prediction, accept the actual rating, compute error, then update the model. RMSE on available preference scores: sqrt(mean((rating − score)^2)). Exclude missing predictions and report evaluated sample count. For actual classifier predictions, report accuracy, liked-class precision, recall/F1 where meaningful, confusion matrix with explicit labels [-1,0,1], and sample counts. Do not conflate a positive score with a predicted class. Undefined metrics or tiny sample sizes should be clearly identified. If models are switched, distinguish pooled results from per-model results and fallback rounds.

### Recommendation performance

Report liked, disliked, neutral fractions over all completed interactions, mean rating `(likes − dislikes)/n`, cumulative reward, rolling mean reward with configurable window, and like-rate or reward curves. Mark random/cold-start/exploration/exploitation and model changes if helpful. Unlike liked-class precision, like rate includes all displayed songs and is not conditional on a predicted like. No claims of superiority without observations. Random rounds may provide descriptive comparisons, but adaptive selection and evolving feedback mean these are not controlled experiments. A separate random-policy session is optional if time allows; never manufacture ratings for unshown tracks or present an illustrative plot as measured data.

### Cross-validation

Support cross-validation on the labeled set once sufficient data exists, using the same known-catalog transforms. Use shuffled seeded KFold for regression and StratifiedKFold for classification when class counts permit; choose folds based on sample size and per-class support and skip when invalid. Effective KNN neighbor count must fit each training fold. Report scores with sample/fold counts and variability; do not use CV performance as proof of catalog-wide generalization because labels are selected adaptively. No compulsory retuning after each rating. If comparing models using CV, use consistent eligible folds and acknowledge selection bias and small n. Optional controlled simulations are not required.

### EDA and clustering analysis

Include data-cleaning diagnostics, feature distributions and correlation matrix; discuss redundant features and model assumptions. Include K-means elbow/inertia, silhouette and centroid/cluster size analysis. Include actual session-based plots only when data exists; empty sessions must produce clear messages. A short live demo is not enough to establish reliable performance. Document limitations: sparse subjective ratings, neutral ambiguity, catalog selection bias, API coverage and identity uncertainty, adaptive sampling, cold-start assumptions, and feature correlations.

## 9. Notebook organization and completion criteria

Suggested sections: introduction; imports/config; data acquisition; cleaning; EDA; preprocessing; K-means analysis; preference models; selection policies; engine; persistence; interface; evaluation; conclusions/limitations and AI disclosure. Use Markdown explanations and small functions; notebook should run from a clean kernel through preparation without blocking for user input. Interactive cells should be explicitly invoked. Evaluation cells should work on an empty or loaded session.

Core complete when the latest local dataset loads and validates, every model and policy is selectable, at least one informative rating can affect cluster rankings, all rating categories persist, no rated song repeats, start/resume and widget/text paths function, logs record pre-feedback predictions, and meaningful evaluation outputs can be generated from real feedback. Tests may use synthetic fixtures for correctness only (not scientific results). User must collect actual feedback to make empirical conclusions.

AI assistance is permitted on take-home projects with explicit disclosure in the report and comments in assisted code cells/blocks, according to the course syllabus. Include such comments and a truthful disclosure note; do not claim tests, human sessions, or empirical findings that were not performed. The oral exam must be completed independently.
