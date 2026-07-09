# Mixtape Bug Hunt — Submission

## AI Usage

I used AI assistance throughout this project primarily for codebase navigation, understanding unfamiliar SQLAlchemy behavior, and verifying hypotheses before committing to fixes.

- Used AI to read through all service files and explain what each function did, including tracing the call chain for playlist retrieval and song rating.
- For Issue #1, AI helped explain the difference between `weekday()` and the streak logic's date comparisons.
- For Issue #3 (duplicate search results), AI initially diagnosed the `outerjoin` on `song_tags` as producing duplicate rows due to join fan-out — a reasonable hypothesis given the raw SQL. However, when we tested this directly against the running app and with a debug script, we found that raw SQL row count was 3 (confirming the join does fan out at the database level), but SQLAlchemy's ORM `Query.all()` automatically deduplicates entities sharing the same primary key. As a result, `search_songs()` correctly returned 1 result, and the bug did not reproduce through the actual `/songs/search` endpoint. This was an important lesson in not trusting an AI's code-level diagnosis without empirically verifying against the running system — the code has a real inefficiency (needless join), but it is not the cause of the reported duplicate-results bug in this environment/SQLAlchemy version.
- For Issue #4, AI helped by comparing the working `add_to_playlist` notification pattern against `rate_song` line-by-line to spot the missing `create_notification` call.
- All fixes were verified by running the existing `pytest tests/` suite and by manually testing endpoints with `curl` before committing.

## Codebase Map

**Main files:**
- `app.py` — Flask app factory and DB setup.
- `models.py` — SQLAlchemy models: `User`, `Song`, `Tag`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus association tables `friendships`, `song_tags`, and `playlist_entries` (the latter includes a `position` column controlling playlist song order).
- `routes/` — thin controllers (`songs.py`, `playlists.py`, `users.py`, `feed.py`) that parse requests and delegate immediately to `services/`.
- `services/` — all business logic: `streak_service.py`, `feed_service.py`, `search_service.py`, `notification_service.py`, `playlist_service.py`.

**Data flow — a user rates a song:**
`POST /songs/<song_id>/rate` in `routes/songs.py` calls `notification_service.rate_song(user_id, song_id, score)`. That function validates the score, looks up the `Song` and `User`, and creates or updates a `Rating` row (unique per user+song via a DB constraint). Originally, this function did not notify the song's original sharer — unlike the parallel `add_to_playlist` function, which does call `create_notification()` after adding a song to a playlist.

**Pattern noticed:** every route is a thin pass-through — input parsing and JSON serialization only, with all logic living in `services/`. Notifications follow a consistent `create_notification(user_id, type, body)` pattern, but that pattern wasn't applied consistently to every service action that plausibly warrants one.

## Root Cause Analysis

### Issue #1 — Listening streak resets on Sundays

**How I reproduced it:** Confirmed via `pytest tests/test_streaks.py`, which includes `test_streak_increments_on_sunday` — a test simulating a listen on a Sunday exactly one day after the previous listen, asserting the streak should increment rather than reset.

**How I found the root cause:** Read `streak_service.py` end to end, focusing on `update_listening_streak()`, since that's the only function that mutates `listening_streak`.

**The root cause:** The increment condition was `elif days_since_last == 1 and today.weekday() != 6:`. Python's `weekday()` returns `6` for Sunday, so this clause explicitly excluded Sundays from the increment path, sending Sunday listens into the `else` branch that resets the streak to 1 — even though the user had listened on consecutive days.

**Fix and side-effect check:** Removed the `and today.weekday() != 6` clause so the condition is simply `elif days_since_last == 1:`. Verified with `pytest tests/test_streaks.py -v` — all 5 streak tests pass, including same-day no-double-count and skipped-day reset cases, confirming the fix didn't break other streak behavior.

### Issue #2 — Friends Listening Now shows stale entries from the previous day

**How I reproduced it:** Reasoned through the time math in `feed_service.py`: `RECENT_THRESHOLD = timedelta(hours=24)` combined with `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD` means any listen within the past 24 hours qualifies — not "today" in the calendar sense described in the bug report.

**How I found the root cause:** Traced `get_friends_listening_now()` and confirmed the only recency filter is the rolling 24-hour cutoff, with no reference to calendar day boundaries.

**The root cause:** The feed is supposed to show "today's" listens, but the code implements a rolling 24-hour window instead. A friend who listened at 11pm the previous night is still within 24 hours at 9am the next morning, so they incorrectly still appear.

**Fix and side-effect check:** Changed the cutoff to the start of the current UTC calendar day: `cutoff = datetime.now(timezone.utc).replace(hour=0, minute=0, second=0, microsecond=0)`. Checked `get_activity_feed()` in the same file to confirm it does not use `RECENT_THRESHOLD` and was unaffected.

### Issue #4 — No notification when a song is rated

**How I reproduced it:** Called `POST /songs/<song_id>/rate` via `curl` against the running app, then checked `GET /users/<user_id>/notifications` — no new notification appeared, despite the rating being saved successfully.

**How I found the root cause:** Compared `add_to_playlist()` and `rate_song()` in `notification_service.py` line-by-line. `add_to_playlist()` ends with a call to `create_notification(...)` when the adder isn't the original sharer. `rate_song()` has no equivalent call anywhere in its body.

**The root cause:** The notification call was simply never implemented for the rating code path — an architectural omission, not a broken comparison or typo.

**Fix and side-effect check:** Added a `create_notification()` call at the end of `rate_song()`, guarded by `if song.shared_by != user_id` (matching the existing pattern in `add_to_playlist`) so users don't get notified about rating their own songs. Verified by re-running the same `curl` + notifications-check sequence and confirming a `song_rated` notification now appears; also reran `pytest tests/` to confirm no regressions elsewhere.

### Issue #5 — Last song added to a playlist never appears

**How I reproduced it:** Ran `pytest tests/test_playlists.py`, plus manually called `GET /playlists/<id>/songs` and counted results against the playlist's known song count.

**How I found the root cause:** Read `get_playlist_songs()` in `playlist_service.py`. The query itself correctly orders songs by `position` ascending. The very last line, however, is `return [song.to_dict() for song in songs[:-1]]`.

**The root cause:** The `[:-1]` slice explicitly discards the last element of the already-correctly-ordered song list before returning it — always dropping whichever song is currently last by position, which is always the most
