
---

## 6. `.agents/skills/bookworm-offline-client/SKILL.md`

```markdown
---
name: bookworm-offline-client
description: Use When building or changing the installable PWA shell, service worker caching, offline saved lessons, queued submissions and sync, local storage limits, sign-out data wipe, read-aloud, the equation keypad, the LaTeX renderer, queue status labels, or the loading/offline/failure/empty screen states. Keywords - PWA, service worker, IndexedDB, offline, queue, sync, storage quota, TTS, read-aloud, equation keypad, LaTeX, F6 keypad, F7, F10. Paths - src/client/, src/contracts/.
---

Load When: a task affects what works with no or weak connection, local data, audio playback, equation input or display, or the standard screen states.
Skip When: the task is purely server-side or about how AI calls behave.

## Purpose
Keep the study loop usable on a basic phone with weak data. Local data stays small, is never sent twice, and is wiped at sign-out. This skill also owns the client's equation input and display.

## Steps
1. Read PRD F6 (keypad), F7, F10, Journey C, §3.4 required states, §4.1 speed and accessibility limits, E12, E14-E16.
2. Client code goes in `src/client/` (owner-confirmed). Tests run on Vitest and dates use date-fns (owner-confirmed; versions unconfirmed). WAT is fixed UTC+1 with no DST, so use a fixed offset and add no time-zone package (owner decision).
3. Service worker: cache the app shell only, inside the download limit in §4.1. Version the cache and delete old versions when a new one starts.
4. Saved lessons: keep the F10 number of most recent lessons in IndexedDB. Remove the oldest first. Check the F10 storage limit before every write. 20 most recent lessons must open offline within 3 seconds.
5. Equation keypad: give each symbol listed in F6 within the F6 tap limit. It outputs a LaTeX string. Ask before adding a renderer library, and load it after first paint so the first download stays small.
6. Queue: make one submission key when the student writes the item (format: bookworm-session-flow step 5). Send the same key on every attempt.
7. Sync in order, with growing waits between tries. Show plain status labels (bookworm-ai-quality step 10): "Waiting to send", "Sent", "Waiting: no sessions left this month".
8. Storage full: keep unsent work first. Ask before deleting anything.
9. Sign-out removes all local study data, including lesson caches (E16).
10. Read-aloud: browser text-to-speech with play, pause, replay and the three speeds in F7. Playback starts within 2 seconds (p95). With no English voice, show the full text and the unavailable-audio notice.
11. Every online screen has four states: loading with progress text, offline, failure with retry, empty.
12. Meet the §4.1 accessibility and touch-target limits at its narrow and wide widths.

## Done Checklist
- [ ] End-to-end test: with the network off, saved lessons open and equations still render.
- [ ] Test: 20 most recent lessons open offline within 3 seconds.
- [ ] Test: each F6 keypad symbol is reachable within the tap limit and produces valid LaTeX.
- [ ] Test: one queued item replayed five times gives one server result.
- [ ] Test: writing past the storage limit keeps unsent items.
- [ ] Test: after sign-out, IndexedDB and Cache Storage hold no study data.
- [ ] Test: no English voice shows the text.
- [ ] Test: playback starts within 2 seconds (p95).
- [ ] Test: initial download ≤ 300 KB compressed; session transfer ≤ 700 KB.
- [ ] Each touched screen has a test or screenshot for all four states.

## Example
Pseudo-code:
```ts
queue.add({ key: newSubmissionKey(), kind: "explainBack", payload, status: "waiting" });