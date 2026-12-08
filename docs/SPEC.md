# KCPR DATA 3301 notebook specification

- **Course** — Introduction to Data Science, Cal Poly, Fall 2026
- **Group** — The Experience
- **Component owner** — Carter Spreen
- **Project submission** — December 10, 2026

## 1. Deliverables

- [`notebooks/recommender.ipynb`](../notebooks/recommender.ipynb) learns a listener's preferences from sequential feedback and suggests new songs from the known KCPR catalog.
- [`notebooks/musical-key.ipynb`](../notebooks/musical-key.ipynb) compares course classifiers that try to predict full key from the catalog's numeric track features.

Use short, executable cells with named intermediate DataFrames and visible results. Follow the team's loading and cleaning style and the author's course conventions. Keep the player code separate from the recommender's modeling cells.

### Running the notebooks

From the repository root, enter `nix develop` and select the project's `.mamba/envs/data-science/bin/python` kernel in VS Code or JupyterLab. Run all cells in either notebook. The loading cell prints the local CSV directory or the Git commit used for that run. For the recommender, load a session or rate some songs, then rerun the cells under **Inspect the session**.

## 2. Shared data preparation

Read `now_playing.csv` into `track_history` and `track_analysis.csv` into `track_analysis`. Use a configured data directory, local project files, or both CSVs from one pinned commit of the clone's local `origin/data` ref. The two notebooks need neither weather nor track metadata. Keep CI and acquisition scripts with the team.

The `origin/main`, `origin/madi`, `origin/Colin`, and `origin/remi` notebooks convert `request_time`, select columns, and merge on `request_id` and `request_time`. Follow that event join, with the explicit ad filtering used on Remi's branch.

1. Validate unique, nonblank request IDs in each source. Parse request times to UTC datetimes and require them to be present. Remove ads and analyses with missing or blank SoundNet IDs. Select relevant columns so that duration comes from the analysis table. Inner-join the two tables on the event ID and time with one-to-one validation, then report matched and unmatched counts.
2. Drop blank artist/title rows. Normalize whitespace and case for identity checks while keeping readable display names. Drop groups where one SoundNet ID maps to several normalized artist/title pairs or one pair maps to several IDs.
3. Parse analysis duration from `M:SS` to seconds and loudness to dB. Require positive duration and tempo, finite features, loudness between −100 and +10 dB, and source scores in 0–100. Keep legitimate zeros. Normalize enharmonic key spellings such as G♭ and F♯ to one label and accept major or minor mode.
4. Drop repeated IDs whose remaining eligible analyses disagree. Keep the first event in request-ID sort order for each remaining song, using the analysis ID as the stable `track_id` index. Report exclusion and final catalog counts.

The numeric features are tempo, energy, danceability, happiness, acousticness, instrumentalness, liveness, speechiness, popularity, loudness, and duration. Both notebooks retain these values in their raw units in the song table.

**Verification snapshot.** On local `origin/data` commit `da058da49561`, there were 21,591 broadcasts and 9,838 analyses. After excluding 6,144 ad broadcasts and 183 failed analyses, the event merge returned 9,655 rows. Identity checks left 9,061 broadcasts. Excluding 12 malformed durations and deduplicating left 2,385 songs across 24 keys. The twelve malformed durations had a seconds field of 60. These counts describe that snapshot.

## 3. Recommender

### Features and scores

Use `make_column_transformer` with `StandardScaler` on the eleven numeric features and `OneHotEncoder(drop="if_binary")` on key and mode. Fit it once on the full known catalog. Fit K-means on that transformed catalog with a starting value of ten clusters and seed 42. The number of clusters is capped by the number of distinct feature vectors. Show cluster sizes and raw audio summaries.

The listener rates each shown song as −1 (dislike), 0 (neutral), or +1 (like). Only prior ratings for songs still matching the catalog train the preference model. The model selector offers:

| Model | Score |
|---|---|
| Weighted K-nearest neighbors (default) | Distance-weighted mean rating among up to five nearest rated songs |
| K-means clusters | Sum of ratings in the candidate's cluster divided by its rating count plus one |
| Logistic regression | P(like) − P(dislike), assigning zero probability to classes absent from the fitted model |

The cluster rule is $(L_k-D_k)/(L_k+D_k+N_k+1)$. An unseen cluster scores zero. One like or dislike gives a cluster +0.5 or −0.5. Neutral increments the denominator. Use cluster scoring if fewer than two distinct ratings are available.

### Selection and player

Use one policy. Choose the maximum score across unrated tracks and break ties with a seeded NumPy generator. All candidates tie when there are no ratings. Exclude previously rated IDs, including neutral ratings and IDs missing from a new catalog. Record the score and actual model at recommendation time, before receiving feedback.

Use the ipywidgets player with Spotify search links, three rating buttons, a model selector, and Load and Save. When saved sessions exist, starting fresh uses **New session** and an explicit **Load** click. With an empty session directory, the player shows the first recommendation immediately. Each rating autosaves to `ratings.json` in the session's folder. The player can load older `state.json` histories. It validates saved song identities, ratings, and available scores before switching sessions. Compatible pending songs and historical predictions carry forward. Git ignores new session folders. Saving to the previously committed session updates its tracked ratings file.

### Session inspection

Show the rated training rows and highest scores for unrated candidates. For completed interactions, report the observed rating fractions, mean reward, and RMSE from the scores logged before feedback, excluding missing predictions. Historical sessions can mix models and feature representations. These statistics describe the songs shown under adaptive selection.

## 4. Musical-key prediction

### Target and inputs

Predict full key as normalized tonic plus major/minor mode, for example F♯ minor. The target comes from SoundNet. The predictors are the eleven numeric track features. Key, mode, Camelot and its derivatives, IDs, timestamps, artist/title, and recommender feedback are outside the predictor table.

### Split, models, and selection

- Split the deduplicated song table once into a stratified 75% training set and 25% test set using seed 42. Keep each track on one side. Require at least four songs per observed key to support the stratified comparison.
- Reuse stratified training folds with up to five splits. Compare a most-frequent-class `DummyClassifier`, `KNeighborsClassifier`, `LogisticRegression`, `DecisionTreeClassifier`, and the RBF `SVC` from DS17. Use a small `GridSearchCV` grid for each feature-based model. Fit scaling inside the KNN, logistic, and SVM pipelines. The tree uses the original numeric measurements.
- Rank the feature-based models by cross-validated macro F1, which weights every key equally. Report cross-validated accuracy as a secondary metric. Compare the selected model with the majority baseline on the held-out set using exact-key accuracy, macro F1, and tonic accuracy. Show a labeled confusion matrix and an example table of mistakes.

The evaluation measures agreement with SoundNet on held-out KCPR songs. The features are track-level summaries and the split can contain songs by the same artist on both sides.

**Verification snapshot.** The split had 1,788 training songs and 597 test songs. The RBF SVM with `C=10` led the feature-based models by cross-validated macro F1, scoring 0.058 compared with KNN's 0.052. On the same test split used for the earlier KNN report, SVM achieved 8.4% exact-key accuracy and 0.044 macro F1, compared with KNN's 6.9% and 0.036. The majority baseline scored 10.6% accuracy and 0.008 macro F1. Use a new set of songs for independent confirmation.

## 5. Completion and academic requirements

Both notebooks should run from a clean kernel with the project's `data-science` environment. Validate that they use the same clean song table, that the recommender can resume without repeating rated IDs, and that musical-key model selection uses training folds only. Recompute metrics by running the notebook on the current snapshot.

The final clean-kernel run used Python 3.14.10, pandas 3.1.2, and scikit-learn 1.9.1. On the snapshot above, both notebooks produced identical catalog rows. The classifier's split had disjoint track IDs and its confusion matrix accounted for all 597 test songs. The recommender loaded the existing 42-rating session. The regression suite passed with `python -m unittest discover -s tests -v`, including the widget callback and damaged-save checks.

The course permits AI assistance with explicit disclosure in reports and comments in assisted code. Keep assisted-cell comments and the disclosure note in each notebook. The owner should independently explain the analysis and complete the oral demo.
