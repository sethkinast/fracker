# Sixty-fourth pass — OCR universe from the runtime cache, reward trigger reword (v0.5.59)

Verification addendum: #130.

Two live failures from the same game update, released by Seth
2026-12-21 09:26 EST ("yeah, need to do something. I opened new
relics and none were recognized") with the trigger amendment
09:45 EST. Explicitly NOT in this pass: the p75
acquisition-budget value model (needs Seth's confirm), Maroo
mission-completion detection (mechanism choice pending), the
profile long-TTL direction (held), the invalid-payload latch
follow-up (pending), the chime volume tweak (parked), and the
pass-38 template gate (owed).

## 1. The universe gap

The planner fetches `relictables.json` / `wishlist.json` from
Xuerian on a 7-day TTL into the runtime cache dir
(`fetch_static`, src/fetch.rs), so planning knows new relics and
parts within about a week. But the OCR admission universes were
built by `load_universe(data_dir)` from the seed copies shipped
in the flatpak (`data/cache/…`) — no fetch on that path. A relic
or prime part newer than the seed could not be OCR-admitted:
pack cells refused, reward names could not hold. Precedent:
Axi C13 in pass 60. This time the seed was 40 relics and 3 gear
behind upstream (Kullervo/Rauta/Vitrica Prime), and Seth's pack
openings credited nothing.

The fix:

- `load_universe(data_dir, cache_dir)` prefers the runtime
  cache copies (`<cache_dir>/relictables.json`,
  `<cache_dir>/wishlist.json` — the same files `fetch_static`
  maintains) when present and parseable, for BOTH files: new
  prime parts had the identical gap on the reward-name path.
- Fallback is fail-soft and total: missing, unreadable,
  unparseable, or empty cache copies all yield the seed
  universe — never an error, never an empty universe. A corrupt
  cache cannot break capture. Only a broken seed errors, as
  before.
- Mid-session refresh: `CaptureData` records a stamp (mtime +
  length of each cache copy) of what its universe was built
  from; `refresh_universe_if_stale()` rebuilds when the stamp
  differs, fail-soft (a rebuild error keeps the current
  universe). Called at every capture-episode start: reward
  burst, pack-watch arm, inventory-capture worker. (Each
  episode already loads `CaptureData` fresh, so a planner cache
  refresh during the resident's life is picked up at the next
  episode without a restart; the stamp check covers a refresh
  landing between load and use.) Within a single pack watch
  (≤60 s) or inventory session the universe stays as built —
  the next episode sees the refresh.
- Callers thread the real cache dir: resident episodes pass
  `opts.report.cache_dir`, `--ocr-ingest` passes
  `config::cache_dir()`. Tests and the measurement examples
  pass a nonexistent cache dir, pinning the seed-only universe
  so corpus measurements stay reproducible.
- The committed seed copies are refreshed to current upstream
  in this pass (fresh `relictables.json` / `wishlist.json`
  pulled over `data/cache/`, `--bake-relics` normalization
  applied), so the fallback itself is current today: 801 ->
  841 relics (40 new, incl. Axi K13/K14, Meso V18–V21, Neo
  R6–R8), roster +Kullervo Prime, Rauta Prime, Vitrica Prime
  (11 new parts). Parent icons for the three new gear added to
  `data/icons.json` (CDN-verified 200s; the WFCD items search
  index lags the image CDN), and the radius-class member pin
  moves 51 -> 52 (Kullervo Prime Neuroptics Blueprint).

Known remaining seed readers (out of scope, cosmetic): the
toast parent-icon lookup (`parent_gear_for`), the pre-credit
NEW-line roster read, and the unverified-toggle roster
validation still read the seed wishlist. With the seed current
they are correct today; they would lag again at the next prime
release until a seed refresh — the credit itself is unaffected.

## 2. The reward trigger reword

DE's update reworded the reward-arming EE.log line:
`VoidProjections: <account-id> gets reward <path>` no longer
occurs, so reward bursts never armed on current game builds.
The successor is `VoidProjections: local player gets reward
<path>`, confirmed in Seth's log in both a host crack
(t=362.585, Fulmin Prime Blueprint roll) and a client crack
(t=786.413, Forma Blueprint roll). The roll path is
diagnostic-only (arm log line), so this is a pure trigger
rekey in `gets_reward_roll` (src/elog.rs):

- `local player gets reward <path>` classifies as
  `Event::RelicReward` carrying the roll path.
- The old `<account-id> gets reward <path>` form still matches
  (defensive against a DE revert; a line that no longer occurs
  cannot false-fire).
- The exchange traffic still does not classify, pinned by
  negative tests: `Sending reward info from <id> to host!`,
  `Host/Client got reward info from <id>`, `Host sending
  reward info for <id> to <id>`, and both `has reward info for
  all players now` variants (with and without `!`).
- Invariant kept: the context-free `classify` never produces
  `RelicReward`; only `classify_with_account` does.
- Solo fissure is unproven in samples; `local player`
  semantics cover it by construction. Live-check item below.

## Gates

- 4 new universe tests: cache-only relic + cache-only part
  admitted; seed-only fallback with empty and nonexistent
  cache dirs; corrupt and empty cache copies fall back to
  seed; mtime/length-stamp rebuild mid-session (and no rebuild
  when unchanged).
- 1 new elog test: host + client `local player` samples arm
  with the roll path; all exchange-traffic shapes refuse.
- Suite: 540 passed / 0 failed (lib 510 = 505 + 5 new;
  ab_pass61 1, golden 15, packaging 7, resident 6, tray_quit
  1). The ab_pass61 corpus runs against the refreshed seed:
  false holds stay 0. (First suite run on the refreshed seed
  failed exactly the three seed-currency pins — unbaked
  Vanguard era, three missing parent icons, radius-class
  count — each fixed at the source above, none weakened.)
- `cargo build --release --locked --offline` green pre-tag;
  lock diff = version line only.

## Live verification owed (Seth's)

- Opening a pack containing a post-seed relic credits its
  cells; a reward screen naming a new part holds. (The packs
  opened 2026-12-21 are consumed; those contents do not credit
  retroactively — stock reconciles on the next recapture.)
- A fissure crack arms the reward burst on the `local player`
  line (host and client), and a solo fissure arms it too
  (unproven in samples).
