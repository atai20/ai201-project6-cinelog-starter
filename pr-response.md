# PR Response Doc — CineLog Watchlist Feature

## AI Usage

I used Cursor’s AI coding assistant for codebase orientation before addressing comments: summarizing `models.py`, walking through `add_to_collection()`’s deduplication and return behavior, and comparing that pattern to the watchlist service. I verified each explanation against the actual source before writing code myself (for example, confirming the duplicate check queries `filter_by(user_id, film_id)` and raises a domain error rather than relying only on the DB constraint).

For Comments 4 and 5, I drafted my own positions first, then asked the assistant to play devil’s advocate. For visibility, the counterargument that “privacy-first defaults are safer for sharing accidental spoilers or private intent” pushed me to acknowledge that tradeoff more explicitly and to note that the `public` column already supports opting out. For sort order, the counterargument that alphabetical helps long “to-watch” queues made me lean harder on consistency with `get_collection()` and the watchlist’s chronological use case (recent saves vs. backlog), rather than treating personal preference as enough.

I also used AI as a final check that rewritten commit messages followed Conventional Commits and that each commit represented one logical change — then confirmed that against `CONTRIBUTING.md` myself.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match the project’s `verb_to_noun` convention documented in `CONTRIBUTING.md` and mirrored by `add_to_collection()` / `remove_from_collection()` / `get_collection()`. Updated the only call site in `routes/watchlist/watchlist.py` (import + POST handler). Project-wide search for `save_to_watchlist` returned zero matches afterward.

**How I verified:** Searched the repo for any remaining `save_to_watchlist` references. Ran `pytest tests/ -v` to confirm the suite still passed after the rename.

## Comment 2 — Deduplication
**What I did:** Mirrored `add_to_collection()`: after the film-exists check, query `WatchlistEntry` by `(user_id, film_id)`; if a row exists, raise a new `AlreadyInWatchlistError` instead of inserting again. Updated the POST `/watchlist/<user_id>/add` route to return 404 for `FilmNotFoundError` and 409 for `AlreadyInWatchlistError`, matching `routes/collection.py`. Also added a matching unique constraint on `(user_id, film_id)` on `WatchlistEntry` when restoring the model after the UUID rebase.

**How I verified:** Compared the control flow line-by-line with `add_to_collection()` in `services/collection_service.py`. Ran `pytest tests/ -v` after the change.

## Comment 3 — Missing test
**What I did:** Added `tests/test_watchlist.py` modeled on `tests/test_collection.py`, including the same `app` / `sample_user` / `sample_film` fixtures. Implemented `test_add_to_watchlist_nonexistent_film_raises` as the direct equivalent of `test_add_to_collection_nonexistent_film_raises` — assert that a missing `film_id` raises `FilmNotFoundError`.

**How I verified:** Ran `pytest tests/test_watchlist.py -v` then `pytest tests/ -v` (all tests passed). After the UUID rebase, updated the fake ID to `"00000000-0000-0000-0000-000000000000"` so the test matches the post-refactor ID type used in `test_collection.py`.

## Comment 4 — Default visibility
**My position:** Keep `public=True` as the default for new `WatchlistEntry` rows.

**Reasoning:** CineLog is a community film-tracking product: the existing collection surface is about sharing what you’ve watched, and a watchlist is a natural “what I’m planning next” companion for discovery among friends. Defaulting to public matches that social posture and removes a setup step for the common case — someone saving a film and wanting it visible in profile/browse flows without digging through settings. The model already stores a `public` flag, so privacy-conscious users can still opt out at the data layer. Leaving `True` without documenting it would have been accidental; documenting it makes the default an intentional product choice aligned with CineLog’s “share your film life” framing rather than a silent column default.

**Tradeoff acknowledged:** Privacy-first (`public=False`) would better protect users who treat a watchlist as a private backlog or who don’t want spoilers/intents leaked. Public-by-default can surprise people who assume “saved for later” means private. I’m accepting that risk because CineLog’s core loop is social discovery; the mitigation is a clear default in docs, an explicit `public` field on responses, and an API/UI path to flip visibility — not silently shipping a private-by-default list that undercuts browsing features.

## Comment 5 — Sort order
**My position:** Agree with the reviewer — sort by `date_added` descending (newest first). Implemented that in `get_watchlist()`.

**Reasoning:** A watchlist is a queue of intent over time. When users open it, the useful questions are usually “what did I just save?” and “what’s been sitting here longest?” — both chronological. Alphabetical title order is stable for browsing a large catalog, but it fights the mental model of a personal backlog and makes recent saves harder to find as the list grows.

**Engagement with reviewer's point:** The reviewer argued most users want to see recent additions first. That matches how `get_collection()` already works (`.order_by(CollectionEntry.date_added.desc())`), so adopting the same ordering keeps list surfaces consistent across CineLog. I’m deliberately *not* keeping alphabetical: title order only helps if the primary job is lookup by name, which we don’t have evidence for on watchlist views, whereas date-added matches both the reviewer’s user story and the existing collection precedent. If we later need A–Z, that should be an explicit sort query param — not the silent default.

## Comment 6 — Rebase
**What conflicted:** Rebasing onto updated `main` brought in the film-ID UUID refactor. Main’s rewritten `models.py` no longer included `WatchlistEntry` (the model lived only on the pre-refactor feature lineage), and watchlist code/docs still described `film_id` as an integer. Auto-rebase completed without a conflict marker, but the resulting tree was inconsistent: watchlist services imported `WatchlistEntry` while `models.py` no longer defined it, and the nonexistent-film test still used an integer fake ID.

**How I resolved it:** Restored `WatchlistEntry` on top of post-refactor `models.py` with `film_id` as `String(36)` UUID (matching `Film` / `CollectionEntry`), added the same style of unique `(user_id, film_id)` constraint and `backref` relationships used by collection, updated service/route docs from int → UUID, and changed the fake missing ID in `test_watchlist.py` to a UUID string.

**How I verified no conflict remains:** Confirmed `git log --oneline --merges origin/main..HEAD` is empty (no merge commits). Grepped watchlist/models for remaining integer `film_id` assumptions. Ran `pytest tests/ -v` successfully on the rebased branch.

## Commit history (`git log --oneline`)

![git log --oneline on feature/watchlist](git-log-screenshot.png)

```
docs: add pr-response.md with visibility and sort order decisions
fix: update WatchlistEntry film_id to UUID after main branch refactor
fix: sort get_watchlist by date_added newest first
test: add test for nonexistent film_id in add_to_watchlist
fix: add deduplication check to prevent duplicate watchlist entries
fix: rename save_to_watchlist to add_to_watchlist per naming convention
feat: add watchlist model and endpoint
```

Linear history on top of `origin/main` — no merge commits (`git log --merges origin/main..HEAD` is empty).

## PR Description

### Summary
Adds a watchlist so CineLog users can save films they intend to watch later. The feature includes a `WatchlistEntry` model, `add_to_watchlist` / `get_watchlist` service functions, and REST endpoints under `/watchlist`.

### Design decisions
1. **Default visibility:** New watchlist entries default to `public=True` so sharing and discovery stay aligned with CineLog’s social film-tracking loop; users can still store `public=False` when they want a private backlog.
2. **Sort order:** `get_watchlist()` returns films newest-first by `date_added`, matching `get_collection()` and the reviewer’s preference for recent-save visibility over alphabetical titles.

### How to test manually
1. Create/activate a venv, install `requirements.txt`, and run `python app.py`.
2. Create a user and film (via your usual DB/setup path or by inserting rows), noting their UUID `id` values.
3. Add a film: `POST /watchlist/<user_id>/add` with JSON `{"film_id": "<uuid>"}` → expect `201` and a watchlist entry payload including `"public": true`.
4. Add the same film again → expect `409` (deduplication).
5. Add a nonexistent film UUID → expect `404`.
6. `GET /watchlist/<user_id>` → expect films ordered newest-first by `date_added`.
7. Optionally run `pytest tests/ -v` to confirm automated coverage.
