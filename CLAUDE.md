# Reindeer Race — Project Context (CLAUDE.md)

## What this project is
A 3D browser reindeer racing game — nine named reindeer (Dasher through
Rudolph) with elf jockeys race a dirt oval with broadcast-style cameras,
photo finishes, and engineered drama. Single `index.html`, Three.js r128,
no build step, deployed to GitHub Pages. Designed for portrait mobile and
TV casting.

**Purpose:** entertainment for the family Christmas gathering. Guests place
bets through the Derby Day betting app (see Related Project), then the race
is cast to the TV and everyone cheers their runner. Races run on demand,
several per evening.

- **Live:** https://tomkweb.github.io/reindeer-race
- **Repo:** github.com/tomkweb/reindeer-race
- **Current version:** v8.45.6 (version string appears in exactly 4 places —
  bump all together, verify with `grep -c`)

## Deployment
Edit `index.html` on GitHub (web UI works from Android), paste full file,
commit. Pages redeploys in 2–5 min. Other repo files: `scene.gltf`
+ `scene.bin` (deer model, CC-BY-4.0 by DarryleH) and `audio/crowd_*.mp3`
(crowd samples, CC-BY-4.0 by Gregor Quendel) — keep both credit lines.

## Race drama system (the heart of it)
- Base speeds tightly banded (13.6–14.4) + sinusoidal surges → lead
  changes. v8.27.0 (Tom: "more like TV"; a real Derby has 1-4): `surgeF`
  0.030–0.073 gives ~5.5 lead changes/race held ≥1s (p10 4, p90 7), closer
  still wins ~80%. History: ~13 → ~11 (v8.18.2, `surgeF` 0.08–0.19) → ~5.5.
  The lever is surge FREQUENCY; surge amplitude and the per-frame ±1.5% noise
  barely change the count.
- **Measure in the real page:** `?leadsim=100` runs 100 silent races flat out
  (no Flinch, no sound, ~1.2s/race) and prints mean/median/p10/p90 lead
  changes, closer win % and far-turn-leader win % in a green box (#simOut) +
  console. Drive it with Playwright (see Top-3 section). Headless Chrome is too slow for multi-race stats — use
  the Node mirror (scratchpad `leadsim.js` pattern)
- Camera buttons (Auto, Gate, Side…) are HIDDEN since v8.25.1 (Tom); `?cams` in the URL shows them
- Rubber-band compresses the pack (front eased, back helped, ±15% cap)
- **The closer:** one random deer per race sits 7th–9th through 70%, then
  runs a gap-aware kick (speed computed per frame from what's needed to
  catch the front-runner; 1.65× cap). Wins ~80% of races; the other ~20%
  it draws alongside and a nose-cap (99% of rival speed inside 2.5m) keeps
  it a whisker short
- Closer is band-exempt during its kick — WITHOUT this, the band drags it
  back after it takes the lead and it gets re-passed (bug fixed in v7.8)
- **Flinch (v8.25.0 rules):** never race 1, never a 🎓 practice race; from
  race 2 on a 1-in-4 chance per race, never twice in a row (`configureRace`,
  `lastWasGrinch`). `?flinch=1` forces him into every real race for home
  testing. Drops from 42m at the
  stretch halfway point, lands ahead of the leader, steals the race
  (2.2× cap, verified 20/20 vs a winning-mode closer). Takes place 1 in
  results, winner cam, and photo finish. Built from primitives in
  buildFlinch(). NOT bettable in Who Wins? (Derby Day SMS) — Tom taps
  "Flinch won" there and every pool carries over to the next race
- **🎓 Practice race** button (title card, and after a practice race): same
  race, never a Flinch, doesn't count toward raceCount. Used for the guests'
  pretend-money practice round before race 1
- No-fly zone: no new leaps after 72% race distance — hooves down for
  the drive

## Announcer (Web Speech API) — modelled on real broadcasts
Tuned (v8.8.0) from an analysis of WHR's "12 Best Races of 2025" (11 race calls
transcribed; audio + frames measured locally, nothing from it committed):
- **Voice:** British male (the Ascot/York/Leopardstown sound). `GB_MALE`
  preference list: Google UK English Male → Edge "Ryan/Thomas… (United
  Kingdom)" natural voices → Apple Daniel/Arthur → Android `en-gb-x-rjs|gbd`.
  Android Chrome exposes only one "English United Kingdom" voice; its gender
  is whatever the phone's Google TTS en-GB voice is set to (system setting).
- **Pacing:** real callers hold ~3 words/s the whole race and do *not* speed up
  at the finish. Excitement is pitch (calm F0 ~120-135 Hz → ~230-265 Hz at the
  wire, nearly an octave) and volume. `say()` keeps rate near-flat
  (1.0-1.08 since v8.37.0 — Tom: at 1.15-1.25 the names went by too fast) and maps call-site pitch onto 1.15-1.9 — Tom wants a high-energy,
  higher-pitched caller (v8.9.0), not a low baritone.
- **Sync (v8.12.0):** `say()` is priority-aware — pri 1 colour (idle only),
  pri 2 lead change, pri 3 landmark, pri 4/force (break, Flinch, winner) cuts
  in. Pri 2-3 wait in a one-line queue instead of chopping the current line;
  queued lines expire (1.8/2.5s), re-check `opts.valid()`, and `txt` may be a
  function so the text describes the race when it's actually spoken.
  Landmarks fire at the REAL track boundaries (`SEG` from S1..S3: first turn
  ~20%, backstretch ~42%, far turn ~60%, homestretch ~82%) — the old round
  numbers called "backstretch" mid first turn. Lead changes (v8.13.0, Tom
  found every-change calls too many): before the turn for home only a change
  held 2.5s gets its own call, ≤1 per 12s (~1.5/race; roll calls name the
  leader anyway); in the stretch every change held 0.6s, spaced 1.2s
  (~4/race). Calls name who was passed. Short lines only (≤3 names). A pre-race line on the Race tap
  warms up the TTS engine so "And they're off!" lands on the break.
  Verify with the Node harness pattern: extract `const ann={` … `// ── CROWD
  NOISE` into a vm with mocked speechSynthesis (duration ≈ words/3s + 0.35s)
  and simplified race physics; v8.11 called 26% of lead changes, v8.12 ~73%
  (the rest are re-passed before they can be called), median delay ~1.1s.
- **Inflection (v8.45.5, Tom: "honor exclamation points"):** engines read "!" flat and pitch is per utterance, so
  `sentences()` splits a line and `speakParts()` queues one utterance per sentence (~20 ms gaps on Windows voices). Interviews use
  `MOOD` ("!" up, "?" slight lift, "." calmer); the caller adds +.2 pitch per "!" (climbing), rate unchanged (names).
  Mid-race calls end in "!" when the front two are within 3/4 length. So punctuation in any script line IS the delivery.
  Testing: real voices share ONE Windows speech engine; run one browser at a time or lines start late and restart.
- The race is 1.25 "miles" = 10 furlongs.

## Voice fallback (v8.18.1) — IMPORTANT
Cloud TTS voices (Edge "Microsoft … Online (Natural)", Chrome "Google …") are
the nicest but intermittently fail with `synthesis-failed`; on 2026-10-25
Edge 155 on Tom's PC had ALL of them failing and the game went silent (only
the crowd played). `ttsVoice()` + `ttsGuard()` now wrap every utterance (race
calls and interviews): on a fatal error or no `start` (6s for cloud voices,
3s offline) the line is re-spoken at once on an OFFLINE (`localService`)
voice — male for Adam/Santa/caller, non-male for jockeys. v8.18.3: one blip
only affects that line (`avoid`); a voice is dropped for the session only
after 2 failures in a row (`ttsFails`, reset whenever a line starts) — the
first version dropped it on one blip and Adam switched voices mid-interview.
ROOT CAUSE on Tom's PC (2026-10-26): **Proton VPN** — with it on, every Edge
"Online (Natural)" voice fails; off, they work. Keep the VPN on by excluding
msedge.exe via Proton split tunnelling. The offline fallback (Microsoft
David) is slow and monotone — it's a safety net, not the intended sound.
v8.18.5: the first cloud-voice failure shows a dismissible banner ("…If a
VPN is on, turn it off (or exclude this browser)…", auto-hides after 20s,
once per session). A page can't detect a VPN directly — the failing voice
IS the signal, and it also covers no-internet/firewall cases.
Diagnose speech with Claude in Chrome on the live page: wrap
`speechSynthesis.speak` to log start/end/error events, then REALLY click a
button (speech without a user gesture fails `not-allowed`).

## Camera system (broadcast structure)
gate head-on (2s hold) → wire cam, then infield rail cam, on the first pass (frames whole pack, real lens
optics: FOV = 2·atan(halfWidth/dist)) → grandstand through turn 1 →
backstretch long holds (9–12s each: telephoto pan, then crane or blimp; was
a cut every 4–6s until v8.27.0) → head-on far turn → ONE wire-cam shot from
the turn for home to halfway (surge-adaptive zoom, blends aim toward the
charging closer) → grandstand side view to the line. One cut in the stretch,
like TV (v8.27.0, Tom: more like TV).
- Blimp tracks the pack from 175m, up-vector rolled (1,0,0) for portrait;
  blimp tags enlarge via `activeCam` (NOT camMode — activeCam resolves
  auto-director picks)
- Stretch drive: tags fan out by running order (rank-based heights) so
  nose-to-nose runners stay readable
- Name tags (v8.10.0): `makeTag()` pills trimmed to the name's width;
  `sizeTag()` holds them at ~3.5% of frame height (0.35-0.9m world clamp) so
  they don't balloon in close shots. Blimp keeps big 3.75m-tall tags
- Framing rule (Tom): the tightest leader-tracking shot must still show the
  leader AND the next two. `fitTop3Fov()` widens (never narrows) the FOV of
  every mode in `FIT_TOP3` until the top 3 (+ landed Flinch) fit in the
  current aspect
- Long-lens shots (v8.14.0): `fitFov()` is the shared real-lens fit (aspect-
  aware, 2°-80°). Wire cam + telephoto now SET their FOV from it on
  `packPositions()` — the old wire formula ignored aspect and had a 14° floor,
  so a 300m+ shot on a landscape PC/TV showed a speck. Landscape frames
  everyone within 30m of the leader; portrait the leading group (12m, ≥ top 3)
- Steadiness (v8.15.0, Tom saw jitter in the tight shots): `steadyGroup()`
  feeds wire + telephoto — soft 12m membership fade, centre = weighted mean
  progress/lane mapped onto the track (lead changes don't move it), lag lead
  from 1s-smoothed `packSpeed` × 1/sm. Fit is on the ground plane (leaps don't
  pump the zoom); zoom out fast/in slow; camera.fov updates on a RELATIVE
  threshold (the old fixed 0.05° made a 1-2% zoom staircase at 3°). Measured
  with a headless harness driving animate() by hand at fixed 1/60 (headless
  rAF barely ticks): telephoto zoom jitter 46→2.8, aim 0.17→0.04; wire zoom
  70→1.7. Telephoto camera now rides OUTSIDE the track (150m off the rail) —
  from its old infield spot the 7-14m infield trees blocked the tight lens
- Infield rail cam (`railcam`, v8.22.0 — Tom: "add a couple more infield shots
  so we can see" the grandstand banner): fixed camera just inside the inner
  rail (x=TR-TW/2-5, 6.3m up, over the canes' hooks), placed midway between
  fence posts, ahead of the leader, skipping spots inside an infield tree
  (`INFIELD_TREES`), ≥25m from the line (stand end wall); pans as the field
  passes, hard-cuts to a new spot once the leaders are 30m past (first pass,
  prog 0.11-0.20). FINAL STRETCH is driven by the leader's z on the
  homestretch, not prog: wire (z>105) → grandstand side-on through the
  finish (z<105). v8.24's rail cam (z≈255) / wire / rail cam (z≈140)
  sequence was replaced in v8.27.0 when Tom asked for "more like TV".
- Across the infield (`across`, v8.24): MID-BACKSTRETCH (leader x=-TR, z
  100-230) — fixed long lens 120m out behind the backstretch at y=6, z=165,
  panning with the field; the grandstand across the infield is compressed
  in big behind them. (v8.23's inner-rail cam there looked outward at empty
  ground — Tom didn't count it.) Cuts INTO and OUT OF fixed cams
  (`FIXED_CAMS`: railcam, across) are hard cuts.
- Run to the line (grandstand, raceFrac>0.88, v8.13.0): side-on from the
  outside rail framing lead room ahead of the leader back to 3rd place, so
  the leader is on the RIGHT (travel is left→right) with chasers trailing;
  camera distance set from that span at a fixed 40° FOV
- Photo finish: camera ON the finish-line axis at the outside rail, deer
  snapped so nose touches the line, forced portrait 480×854 render,
  fenceGroup + finishPoles hidden during the one-frame capture

## Top-3 strip + tags by position (v8.26.0, v8.27.0)
Tom (Dec 2026): 9 similar brown deer + small tags made the race hard to follow.
- `#top3` strip at the bottom: 1st/2nd/3rd chips (silk swatch + name), like a
  TV position tracker. Replaces the old top-right "LEADER" text (`#leader` is
  hidden by CSS). An order change must hold `TOP3_HOLD` (0.35s) before it shows,
  so nose-to-nose runners don't flicker; finishers lock in by place. The landed
  Flinch is included (green chip). Shown from 2s after the break through the
  winner cam; hidden by `configureRace`, `showResults` and the interviews.
- **Tag row (v8.30.0) — what shows the top 3 during the race.** Tom found
  every version of tags hanging over the deer distracting (they bounced with
  the deer and the camera), so while racing (after 3s) ALL 3D sprite tags are
  hidden (`setTagKind(tag,'hidden')`) and `tagRowUpdate()` draws ONE steady
  row of HTML pills (`#tagRow`: ①②③ badge, name, up to 2 bettors "+N",
  always on) with a see-through SVG wedge in the silk colour from each pill
  down to its deer (gradient .55 → .12, faint dark outline for white/yellow;
  NASCAR / replay "tag wedge" look — Tom picked it over thin lines).
  - **Order rule (v8.31.0, Tom, worked out from his screenshots): always
    place order, with 1st on the side of the screen the field is RUNNING
    TOWARD** — running right → 3 2 1, running left → 1 2 3; wedges may cross
    (Tom: fine). Direction = the leader's motion on screen (`trackPos` ~11m
    ahead, needs >8px); head-on shots fall back to which side the leader is on
    vs 3rd. Flips at once within 0.4s of a camera cut (the new camera settles
    a frame late), otherwise only after 1.2s; pills glide through each other
    for 0.5s after a flip. ~6 order changes/race, almost all at cuts.
    (v8.30 ordered by on-screen position instead — Tom wanted place order.)
  - **v8.31.0 bug fix:** a pill re-entering the top 3 was measured while
    `display:none` (0x0), so it sat one pill-height low and broke the
    spacing. It's now measured visible, and re-measured if ever 0.
  - Row height: bottom 18px above the highest of the 3 hats AT GROUND level
    (leaps ignored — they'd bring the bounce back; no leaps after 72%). Moves
    up fast, down slowly past a 24px dead band; top ≥ 64px (shot label /
    buttons), bottom ≤ 62% of the frame.
  - Sideways: each pill glides (~0.17s) toward its deer; neighbours are
    pushed apart before AND after the glide, so they never overlap.
  - A deer leaping above the row gets its wedge from the pill's top edge.
  - Hidden whenever not racing (winner cam, results, interviews, replay) —
    `animate()` and `top3Hide()` call `tagRowUpdate(false)`.
  - Gate line-up, interviews and replays still use the plain 3D name pills.
  - v8.33.0 (Tom: room for longer/more names): each pill shows up to 4 backers
    (+N beyond), the names line wraps, and a pill is capped at a third of the
    screen width so all three always fit.
- **v8.40.0, all three party modes since v8.42.0 (Tom):** `tagCount()` = 5 pills + 5 strip chips, and
  all 9 pills with ALL their guests along the backstretch (`SEG.back`→`SEG.far`; the strip
  stays at 5). Betting party lists up to 6 bettors per pill there (a guest can bet on
  many runners), then +N; just-race pills show the reindeer name only. Landscape: one row, font shrunk to fit;
  upright phone: rows of 3, leaders on top (`tagRowLine` per line). Pills never leave the
  screen; a runner behind the lens keeps its pill without a wedge.
- History: v8.26 big 3D pills + dots → v8.27 numbered, others hidden →
  v8.28 bettors flash on the 3D tags → v8.29 stacking order + smoothing
  (still too bouncy) → v8.30 the row. The 3D ranked/bettor texture code in
  `tagTexture` is unused now but harmless.
- Results board (v8.33.0): wider (≤1040px), each finisher row lists its guests
  (the draw THAT race used: `sweepAward` returns `map` before it redraws; bettors
  in bet mode); photo-finish pictures capped at 34vh so the list stays on a TV.
- Each strip chip shows the bettors on that runner under its name (from
  Who Wins?, below).
- Verified with Playwright driving real Chrome off-screen (headed, so rAF runs
  at full speed): `.venv` python from Derby Day SMS + `python -m http.server`.

## Who Wins? link — paddock card + bettors (v8.27.0)
- The game fetches the betting app's public `GET /tv/race-card` (Who Wins?
  v1.6.0, CORS `*`): per runner odds, money, bettors' short names; race_no,
  locked, practice, carry, pool. Default server
  `https://tomkderby.pythonanywhere.com`; `?ww=<base url>` points elsewhere
  (local test: `?ww=http%3A%2F%2F127.0.0.1%3A5055`), `?ww=off` disables.
  Since v8.32.0 the game only contacts Who Wins? when the device is set to
  "Betting party" (below); `?ww=<url>` forces that mode, `?ww=off` forbids it.
- Fetched on load, every 8s while a title screen is up, and at Start Race
  (snapshot for the strip). Any failure, or runners that aren't our reindeer
  (Derby mode), just hides it: the game never depends on the betting app.
- **Paddock card** (`#paddock`, `renderPaddock()`): on the first title screen
  and the "Race Again" screen, above the buttons: Race N, BETTING OPEN /
  CLOSED / PRACTICE ROUND pill, pool (+ carried over), then the 9 runners in
  post order with silk, odds, $ and bettors. No Flinch mention anywhere — the
  server never sends one either.
- Local test rig: run Who Wins with `DB_PATH=<scratch db>
  BETTING_LOCK_MODE=manual` and `app.run(port=5055)` from `callback_listener`,
  seeded with fake bettors; never point tests at the live app's data.

## Party setup — one build, no URL switches (v8.32.0, Dec 2026)
Three parties in Dec 2026 (settings as of 12/13): Tom's 12/19 (sweepstake, no
betting), Adam's 12/26 (betting, PLAY money), cousin Sandy's 12/26 (sweepstake,
cast from her phone; she gets ONLY the game URL — nothing about Who Wins? may appear on her screen).
- First title screen shows a chooser: **📺 Just the race** or **🎲 Sweepstake**
  (guests' names). "Host options ▸" hides **🎟 Betting party** so Sandy never
  sees it. Saved per device in localStorage `rr_party_v1` (`partyMode()`:
  sweep | race | bet). A small ⚙ Party button on the paddock reopens setup.
- Only **bet** mode fetches `/tv/race-card` (sweep/race make zero requests to
  the betting app — verified). Bet mode paddock adds a PLAY MONEY pill +
  leaders when Who Wins? is in play mode, and a scan-to-bet QR (`qrInto()`,
  qrcode-generator 1.4.4 from jsdelivr, lazy-loaded) for `<ww>/bet`.
- **Sweepstake:** `sweepDraw()` deals every reindeer to someone (guests repeat
  when <9), redrawn after each race (🎲 Draw again on the paddock). Points 3-2-1
  for 1st-3rd (`sweepAward`, guarded by `curRaceId`); a Flinch win or a 🎓
  practice race scores nothing. ⚙ Party has 🧹 Clear scores and (v8.34.0) 🗑 New party
  (`partyClearAll`: names, draw, scores); saving the sweepstake with no names is allowed
  (the paddock then shows "Add your guests' names"). Standings on the paddock and results card list EVERY guest, 0 points included (v8.35.0), as a place/name/points table read DOWN the left column then the right (v8.36.0, `twoCols()`; ties share a place). The results board's finishing order uses the same layout ("Race N results"), guests right beside each reindeer;
  the drawn names show in the tag row / top-3 strip like bettors do.
- Intro: the betting-tip segment (`INTRO_BET_SEG`) only plays at a Betting
  party; otherwise `INTRO_SWEEP_SEG` / `INTRO_CHEER_SEG`. Winner interview adds
  Adam congratulating whoever drew the winner (sweepstake).
- Functions called from inline onclick live inside the IIFE, so they're
  exposed with `Object.assign(window,{...})` — add new ones there.
- Who Wins? side: one database per party, a Tonight switch, play money,
  restore scripts — see the DerbyDaySMS CLAUDE.md "Parties".

## Host guides + phone casting (v8.32.0, Dec 2026)
Sandy's party is 12/26, the SAME night as Adam's, so she runs the race alone,
casting from her phone. Tom visits her Mon 12/14 to set it up.
- `setup.html` — Tom's visit checklist (Trove `setup.html` pattern: tick boxes in
  localStorage `rrSetupChecks`, copy-text buttons, QR to the game): text-Sandy
  questions, phone→TV table (AirPlay / Cast / Smart View / Miracast / HDMI
  adapters / laptop), phone setup, TV test, teaching with screenshots, a
  collapsed "tell her in person" Flinch note, before-you-leave (clear test
  scores!), a text to send on the 26th.
- `host.html` — the guide Sandy keeps (`rrHostChecks`); linked from the game's
  ⚙ Party dialog ("❓ Race night guide"), so it may be seen on the TV: it must
  NEVER mention Flinch or the betting app.
- Shared CSS `guide/guide.css`; pictures `guide/img/*.jpg` are crops of
  Playwright shots with fake names. Launchpad's Reindeer Race card has buttons
  for both pages. When a game screen/step changes, update both pages.
- Phone casting helpers in index.html: Screen Wake Lock from the first tap
  (re-taken on visibilitychange); `navigator.audioSession.type='playback'`
  (iOS 17+: crowd plays with the silent switch on); `manifest.webmanifest`
  (display fullscreen) + apple-mobile-web-app meta + `icon-180/192/512.png`, so
  "Add to Home Screen" opens full screen with no address bar on the TV. iPhone
  home-screen apps keep their OWN localStorage, separate from Safari: set the
  party up inside the icon.
- Sideways phone fix: the title card used to overflow a ~390px-tall landscape
  phone with Start Race off-screen and no scrolling. `.overlay` now scrolls,
  `.card{margin:auto}` (flex centring clipped the top), and a compact
  `(orientation:landscape) and (max-height:520px)` block at the END of the
  stylesheet (earlier placement was overridden) shrinks the title and lays the
  sweepstake draw (`.pdTbl.sw`) in two columns. Verified 844x390, 667x375,
  412x880, 1280x720.

## Announcer additions (v8.27.0, more like TV)
- Backstretch landmark = ONE roll call through the whole field, front to back
  ("...and Rudolph last of all"), as real callers do. Colour calls pause ~7s
  after it.
- Movers: a runner (not the closer, which has its own call) that has made up
  3+ places in ~8s and is now 2nd-4th gets one "on the move" call per race
  (`ann.rankHist` sampled each second).

## Track & geometry
STR=320, TR=120, CIRC≈1394m (race 1.25 laps ≈ 1742m; first homestretch
prog 0.016-0.20, backstretch ~0.42-0.60 (runners travel +z), final
homestretch prog ≥0.816 (runners travel −z)), TW=14. Oval centre (0, 160). Track runs CCW
(`u = 1-p` in trackPos). Gate at p=0.75, finish at cumulative 2.0
(1.25 laps). Ground plane 2400×2400 centred on the oval — it was 800×800
at the origin once and the far turn hung off the edge (the "blue band").
Changing STR/TR requires auditing every camera position and camera.far.

## Pre-race interview — Intro button (v8.17.0)
- Title screen: 🎤 Intro · Start Race. 🔴 Calibrate Nose is HIDDEN (v8.18.6)
  unless the URL has `?cal` (a stray backspace byte in that check meant `?cal` never worked until v8.27.0; code kept — it was needed again once). Calibration was
  removed in v8.17.0 and RESTORED in v8.17.1 — seeing Rudolph up close in the
  interview showed the nose needs re-tuning. Tom reads x/y/z off the panel
  ("Tell Claude: …") and the values get baked into `noseOff`. Current:
  x=0.02 y=-0.72 z=0.02 (v8.17.2). Keep the slider `value=`s in the
  calibration panel in sync with `noseOff` so the panel opens at the real spot.
- NPN (North Pole News) reporter **Adam** interviews **Santa** and Rudolph's
  jockey **Hermey** (`ELF_NAME` — the 1964 TV special's would-be dentist) on
  the track in front of the grandstand (`INTRO_SPOT`). Santa/Adam are built
  from primitives (`buildSanta`/`buildReporter`) at race scale (~1.7×) with
  sRGB→linear colours (raw hex reads pastel under the sRGB output).
- `INTRO_SCRIPT`: 6 segments × 2-7 variants (~1,000 combos), ~85-95s spoken.
  NO Flinch segment at all since v8.25.0: guests must not hear of him before
  he lands (Tom, Dec 2026: "no mention anywhere before"). Don't add one back.
- Voices: Adam en-US, Santa = race caller's en-GB male at pitch .55, Hermey
  en-AU at pitch 1.9 — separate accents because Android has one voice per
  locale. Captions + name supers in an HTML lower-third; a timer fallback
  advances lines if speech is muted/unavailable.
- Camera: TV cuts per line (wide on open/close, two-shot on questions,
  close-up on answers) framed from the characters' real head positions;
  camera stays ≤11m out so the inner rail isn't in the lens. Lights are
  softened during the interview and restored after.
- Rudolph is moved to the spot and restored on exit; tags hidden meanwhile.
- v8.18.0 (Tom's review): ⏸ Pause beside Skip (cancels the line + freezes;
  Resume replays the line — Android ignores speechSynthesis.pause()). Order is
  Santa · Adam · Rudolph; Adam's mic arm is one-bone IK aimed at the
  speaker's mouth (`setFromUnitVectors` in Adam's local space). Jockey rides
  facing forward; only his HEAD turns to camera (`elf.userData.head` — head
  parts live in their own group in `makeElf`). Elves got a mouth and real
  riding legs (thighs over the back, shins down the sides) — the old straight
  legs ended inside the deer and the boot box poked out of the flank. Nose is
  Santa red (sRGB→linear, emissive 1.1). Adam's mic arm has an ELBOW
  (v8.18.2): talking = two-bone IK (hand under his chin, elbow down/out,
  forearm + mic pointing up at his mouth); guest talking = straight reach. "Louder" = crowd target 0.04 during
  shows + softer show cheers (speech volume can't exceed 1).

## Winner's interview (v8.18.0) — results screen "🎤 Winner Interview"
- Same engine (`startShow(kind)`, kind 'pre' | 'win'; `intro.star` is the
  featured runner). Winner's circle at `WIN_SPOT` (z=24, just past the line);
  Santa presents the Golden Carrot (gold prop, raised on his presenting line).
- `JOCKEYS` (NAMES order; Tom confirmed all 9 on 2026-12-13): Pepper Minstix, Sugarplum Mary, Shinny Upatree,
  Alabaster Snowball, Wunorse Openslae, Bushy Evergreen (popular elf lore),
  Jingle Jangleton, Tinsel Twinkletoes (ours), Hermey. Each jockey gets a
  slightly different voice pitch.
- `buildWinnerScript` uses `raceStats` (reset in configureRace): `margin` in
  lengths when the winner crossed (`recordWinner`), `far` = running order at
  the far turn. Story branch: photo finish (<0.6 L: nose/head/neck) → came
  from ≥4th at the far turn → runaway (≥4 L) → else the runner-up "pushed you".
  Never declares a result the race didn't produce.
- Flinch wins → Adam interviews Flinch (US voice pitched to a sneer,
  laugh pose on "heh/mwah"), Santa: "Somebody check his pockets."
- Test harness pattern: stage results (set `place`, `raceStats`), call
  `startShow('win')`, log `intro.lines` — no need to run a race.

## Grandstand + crowd (v8.16.0)
- `STAND` (x0=TR+TW/2+8, 12 rows × 1.7m deep × 0.85m rise, z 6→240) along the
  OUTSIDE of the homestretch; finish line (z=0) at its near end. Banner wall
  "★ THE REINDEER DASH ★" above the top row.
  End walls (v8.19.0) are raked like a handrail — 1.1m above the tiers,
  following their slope — not full back-wall height; `standTopAt` only
  treats the back wall as tall.
- Starting gate (v8.19.0; text "The Reindeer Dash" since v8.22.0 — Tom: match the game name): sign on two uprights, its
  bottom ~7.5m up so the name tags in the gate shot sit below it, not on it.
  Uprights sit 0.2m BEHIND the sign (−z; v8.19.1) so they don't cross its face.
- ~1,700 spectators = 4 InstancedMeshes (body/head/arms/Santa hats on ~35%),
  per-instance colour, `frustumCulled=false` (instances span 230m; base
  bounds would cull them). ALL animation is in the vertex shader
  (`crowdMaterial` onBeforeCompile, per-instance `aPhase`) driven by
  `crowdU.uT/uEx`; `uEx` follows `crowd.level`, so the stand erupts with the
  audio. ~100k tris, 4 draw calls, no per-frame CPU. No shadows on the crowd.
- Stand banner (v8.21.3, Tom: flickered from the backstretch even with FX off):
  it sat 2cm off the back wall and z-fought at ~300m. Now 15cm out +
  polygonOffset -4, anisotropic filtering, `fog:false` (fog washed the red to
  pink). Banner-strip flicker metric on a slow long-lens pan: 20.6 -> 5.1.
  RULE: anything laid on a surface that's seen from far away needs real
  separation (10cm+) or polygonOffset — near=0.1 leaves ~5cm of depth
  resolution at 300m.
- Cameras: `liftOverStand(tp,ta)` raises any camera whose line of sight
  crosses the stand (`standTopAt` incl. the taller back/end walls) — applied
  to every directed shot and the winner orbit. Telephoto on the homestretch
  switches to the INFIELD side at 25m (over the 7-14m trees) so the crowd is
  backdrop, not a wall in front.
- Headless note: the blimp view crashes headless SwiftShader ("Abnormal
  renderer termination") — pre-existing, not the crowd. Use a fixed-vantage
  `__VIEW` override in the test page to inspect the stand.

## Realistic look (v8.41.0, live since v8.42.0, 2026-12-23; Tom approved)
Tom (12/23/26): "more realistic, less game like". All procedural, no downloads:
- REALISM KIT block: `noiseMap()` = one mip-mapped tileable noise texture that drives
  everything; `detail(mat,key,space,{col,nrm,emi})` patches a standard material (each needs its
  own `key`: it is the shader cache key). Ground octaves are rotated (R1/R2) or a grid shows.
- Deer: `coatMat` caribou pattern from the bind pose, `antlerMat`, and `addFur` = 8 fur shells,
  one shared geometry, PC only (`HQ`), shown only in close shots with FX on (`furUpdate`).
- Antlers (v8.45.4, Tom: racks too large): `shrinkAntlers` / `ANTLER` narrows the model's 3.3 m spread to ~1.5 m
  (half the 3.1 m body, like a real bull), each side shrinking toward its root on the skull.
- `makeElf` rebuilt (scale 1.85, was 2.2; curved saddle cloth), `makeFir` trees, `turfMat` /
  `snowBankMat` / `dirtMat` ground, clouds + forest ridges in SKY_FS, `kickUpdate` dirt/snow,
  winter-coat crowd (~3,300 on PC, ~1,650 on phones).
- Phones (`HQ` false): no fur, no ground bumps; `fpsGuard` lowers resolution under 33 fps.
- Measured on Tom's PC: 60 fps at 1920x1080 with FX. Tom ran v8.42.0 on Sandy's phone: "worked great".

## Characters (v8.44.0, live since v8.45.0)
Santa, Adam and Flinch rebuilt (Tom, 12/24/26). CHARACTER KIT block: `headGeo` (one sculpted
mesh from soft bumps), `hairGeo` (hair/beard grown off the head shape), `eyes` (blinking lids),
`mouthOf` + `talkFace` (moving lips), `garment`/`strip` (coats, lapels), `sleeve`, `bentArm` +
`poseArm` (two-bone reach; Santa's right hand follows the carrot), `shells` (static fur, PC only).
- Bones/sizes kept: Adam's shoulder (.29,1.52,0), arm .29+.3, heads at y 1.8 / 1.78; the interview
  camera and mic IK depend on them.
- A material with vertexColors on a mesh without a colour attribute renders BLACK: `tint()` needs
  its own material.
- **Flinch replaces the Grinch** (Tom named him, 12/24/26). He is an ORIGINAL character: lanky, icy blue,
  bandit mask, handlebar moustache, patched purple tailcoat, crooked top hat, sack of carrots; floats in on
  an umbrella and bows instead of laughing. The Grinch is copyrighted: don't bring him back or make Flinch
  green, furry or Santa-suited. Race rules are unchanged. The old one was live through v8.42.0.
- The local branch `characters` holds a dropped Grinch model: never push it (main got one squashed commit).
- Who Wins? says Flinch too since its v1.9.0; keep the two apps' wording matched.
- Lip sync (v8.45.2, Tom: Santa's voice was out of step with his mouth): `lip*` functions above `introSpeak`. The
  mouth starts on the speech `start` event, not the caption; one opening per syllable, shut at punctuation; re-aligned by
  `boundary` events where the voice sends them, otherwise by a pace learned per speaker. Jockeys talk too since v8.45.3
  (`elfMouth`: the painted smile is the fixed top lip, a second lip drops below it; hidden in races).
- Jockey head pivot is at z=.055 (v8.45.2): the jacket leans forward, so at 0 the head sat behind the collar.
- Flinch runs (`flinchLimbs`). A 1/2000-size clone at the gate compiles his
  materials early, so his entrance doesn't stutter (worst frame 19 ms).

## Full picture on a phone (v8.45.0)
Tom (12/24/26): "make a full featured phone version for me". Same page, no URL: a phone-only
**✨ Picture: Normal / Full** button left of ⚙ Party (`togglePicture`, saved per phone in
`rr_picture_v1`, reloads the page; race count restarts, names and scores stay). Full sets `HQ` = everything a PC
gets (fur, post FX, ground bumps, full crowd). Normal stays the default for every other phone.
- Too slow: post FX + fur go off first (<40 fps), then resolution drops (<33 fps).
- Browser killed while in Full: the leftover `rr_full_open` note puts the next start back to Normal, with a message.
- Upright phones: the interview's Pause/Skip (`.ihBtns`) sit below the banner; they used to cover "LIVE".
- v8.45.1 (Tom, on a real phone): everyone was blurred on both homestretch passes (wire cam, ~250 m). Phones read
  the depth texture coarsely unless it is declared `highp`, so far runners looked out of focus. Now `highp`, and
  on phones the blur fades out when the subject is 30-50 m away. Reproduce on a PC by rounding depth in the
  shader: `unpackHalf2x16(packHalf2x16(vec2(d))).x`. Emulated phones do NOT show it otherwise.
- Tested in Chrome phone emulation and headless WebKit only, on Tom's PC: real-phone speed is unknown.

## Look / rendering (v8.20.0 — Tom: "overall cheap look on PC browser")
- ACES filmic tone mapping (`LOOK_EXPOSURE`), gradient sky dome that follows
  the camera, and a PMREM environment map from a LINEAR copy of the sky
  (`LOOK_ENV` dims it) so PBR surfaces get sky fill + reflections. Light
  levels: `LOOK_HEMI`, `LOOK_SUN` — all at the top of the LOOK section.
- `linearize(root)` converts authored sRGB hex colours to linear once
  (flag `userData.lin`). Applied to the world at the end of init, elves, the
  Flinch; crowd instance colours convert in place. Santa/Adam already used
  linear colours. Canvas textures (signs, tags, banners) use `srgbTex()` +
  `toneMapped:false` so text stays crisp and saturated.
- Shadows follow the camera (`sunFollow`, called from `render()`): a 2048 map
  sized to what the camera looks at (22–130m half-width, texel-snapped).
  Always render through `render()`, never `renderer.render` directly.
- Ground: noise canvas textures (dirt outside, grass infield as ONE stadium
  `ShapeGeometry`), plus a racing-surface ribbon with harrow lines along the
  track (`buildTrackSurface`, y=0.05). polygonOffset on dirt (4) and infield
  (2): from high cameras the infield otherwise lost the depth fight.
- Post FX (v8.21.0, `fxRender`): scene renders into an off-screen target that
  r128 tone-maps AND sRGB-encodes like the screen, then FXAA, camera motion
  blur (depth reprojection; skipped across cuts; pixels near the focus plane
  stay sharp because the camera tracks the runners), depth of field when
  FOV < 36° (focus = `camAim`, or `FX.aim` = the speaker in interviews), bloom
  on near-white highlights, light grade + vignette. v8.21.2 (Tom: far stand
  "jittery" behind the backstretch telephoto): NO film grain (per-frame noise
  = flicker), motion blur always on (an on/off threshold popped) with streak
  normalised to a 1/60s frame, DOF full strength with a second quarter-res
  blur level for far backgrounds. Flicker metric (mean |f1-(f0+f2)/2| luma
  over the top band, rAF hook + readPixels): 6.7 -> 1.3-1.9 (FX off: 2.6). On unless the
  pointer is coarse (phones); `?fx=0`/`?fx=1` force it (`1` also disables the
  auto-off: two 3s race windows under 40 fps turn it off). Name tags are on
  LAYER 1 and drawn after the composite (crisp, never blurred) — the camera
  sees layers 0+1; the photo finish renders plain (`render(camera,false)`).
- Perf (Tom's PC, RTX 5060 Ti, 1874x922): the game was CPU-bound, ~20ms/frame
  of JS+draw submission. `mergeByMaterial()` folds the fence (~4,000 meshes)
  and curbs (800) into one mesh per material: 11ms/frame, ~55-60 fps WITH FX.
  Measure with a rAF wrapper (time each callback) + a WebGL drawElements count.
- Deer coat tints (`COLORS`) are sRGB and converted (v8.21.0) — raw they read
  cream. Rudolph is '#b0503a' red-brown (pure red read neon once converted).

## Three.js r128 gotchas
- Fog is mixed AFTER tone mapping + sRGB encoding, so `scene.fog` colour is a
  DISPLAY colour. The sky dome writes display colours (no tone mapping) so its
  horizon matches the fog exactly
- r128 applies tone mapping AND output encoding to render targets too (encoding
  from the target's texture) — later versions don't; don't port FX blindly
- PMREM `fromScene` renders into an RGBE target: a ShaderMaterial drawn into it
  must `#include <encodings_fragment>` or every lit surface goes black
- 9 cache-busted model loads (`scene.gltf?n=0..8`) or all deer share one
  skeleton; SkeletonUtils.clone per deer
- normalizeClip() shifts Rundeer keyframes to t=0 or animation never starts
- No CapsuleGeometry (r142+); no OrbitControls without import maps
- camera.lookAt gimbal-locks pointing straight down — blimp uses rolled
  up-vector + offset instead
- Blimp rolls camera.up and photo capture must reset it or captures rotate

## Testing protocol (container)
Local libs at `race_v2/libs/` (npm pack three@0.128.0), model fetched from
raw.githubusercontent (allowed domain). Build test_local.html by swapping
CDN URLs for local paths; inject window.JUMP(p) / window.CAM(m) helpers.
Playwright headless (SwiftShader) for rendering/UI. On this Windows PC,
plain headless Chrome works too: serve the folder (`python -m http.server`),
inject a click on #startBtn + `JUMP`, and for still frames patch the camera
lerp to snap (`a=1`, `currentFov=targetFov`) and drop leadersFrame's 0.55s
lead. Headless windows are never narrower than 500px — a 412px screenshot
silently crops the right edge, so shoot at 500x1040; **race dynamics are
verified in Node simulations** mirroring the exact speed equations —
headless rAF throttling makes live-race timing useless. Syntax-check the
main script block with node vm before every delivery.

## Open items
- Support floor for older phones (Tom's global rule, 2026-12-20) is NOT set for this
  game yet: no oldest iOS/Android version chosen, no older-browser feature check done
- Full picture (v8.45.x) speed on real phones is still unmeasured
- OFFERED, not chosen: pre-recorded voices (generate interview lines — and
  stitched announcer pieces — as audio files) so voices can't fail on the
  night; would need a TTS tool (installing `edge-tts` was blocked by the
  permission system, needs Tom's OK)
- Real-phone verification of drama pacing and camera framing (v8.x)
- Camera ideas from the broadcast analysis (not yet done): real coverage
  uses far fewer cuts — one long telephoto side-on pan carries most of the
  backstretch (Belmont: ~60s unbroken), head-on telephoto into turns, 7-14s
  typical shots; our 4-6s backstretch cuts are busier than TV. Also: a
  running-order strip of silk colours + mini track map with distance-to-go
  (Japan Cup graphics), and a name/number lower-third at the gate
- Closer win-rate knob: `dramaCloserWins = Math.random() < 0.80`
- Better deer model (Rifat3D, Sketchfab, needs PC purchase)
- Real-phone listen to the interview voices (Android accents/pitches)
- Real-phone check of the grandstand's frame rate (~100k extra tris), and of
  v8.20's 2048 following shadow map (phones get no post FX)
- Sound: hoofbeats, Flinch sting still to do. Crowd noise (v8.7.0) uses
  real recordings in `audio/` — a synthesized noise crowd (v8.6.0) sounded
  like static and was dropped. Two loops (`bed` ambience, `excited` chatter)
  crossfade with race phase in `crowdUpdate`; one-shots via
  `crowdRoar(name,vol)`: cheer at gates, surge for the closer, roar at the
  wire. Clips were cut from Gregor Quendel's "Free Crowd Cheering Sounds"
  (opengameart.org) with 3s equal-power loop crossfades; loops skip 50ms at
  each end for MP3 padding. 🔊 mutes both. Crowd must stay clearly UNDER the
  announcer (Tom's call): master `CROWD_VOL` 0.35, ducked ×`CROWD_DUCK` 0.6
  while speaking (0.4 until v8.37.0). v8.37.0 (Tom: too soft until the surge,
  surge could be louder): race level 0.45→0.85 (was 0.28→0.75), surge one-shot
  1.4 (was 0.7) + 3s without ducking (`crowd.noDuckUntil`).
  v8.38.0/v8.39.0 (Tom): the crowd holds steady until the turn into the
  homestretch (`SEG.home`), then builds evenly to the wire: `crowd.build`
  (B = b linear, b = SEG.home→0.99, 1 once they finish) boosts BOTH beds
  ×(1+1.3B) — the bed saturates at L≈0.33, so raising L alone gave only ~+3 dB
  and Tom heard no build. The announcer duck eases with B. A
  DynamicsCompressor limiter sits before the destination. The closer's charge
  plays NO one-shot any more (the surge clip bumped up and died away mid-turn;
  `crowd_surge.mp3` is loaded but unused). The bed/excited loops were
  loudness-levelled (2.5s window, circular) — the bed swung ~6 dB on its 23s
  cycle, which read as swells mid-race. The homestretch call is `force`.
  MEASURED in a real race (Playwright headed Chrome, AnalyserNode tapped on
  crowd.out + shotBus, logged every 0.2s; probe injected before `init();`):
  steady -39 dB ±0.5 mid-race, -38.6 at the homestretch → -24 at the wire. Silent until the first Race tap (`crowd.started`; context
  suspended at load because Chrome auto-runs AudioContexts on familiar sites).
  Pre-race it starts soft and swells through the lineup + 3-2-1 countdown,
  peaking as the gates open (`crowd.preT`).
  One-shot clips are cut to start AT their peak (the source recordings take
  5-6s to swell — the first cut made the gates-open cheer land ~9s late). They
  play on their own `shotBus` that barely ducks (`SHOT_DUCK`), so the roar
  isn't buried under "And they're off!". `crowdUpdate` steps on the audio
  clock, not frame dt, so swells don't lag on slow phones. Gates open: cheer
  + instant level jump, no announcer duck for 3.5s. Audio URLs carry
  `?v=VERSION` — Pages caches files ~10 min, and a stale clip once made the
  start surge seem ~9s late on Tom's phone.
  v8.11.0: Tom said it sounded like a rugby match and wants men/women 50/50.
  `excited` loop is now CC0 Freesound #486215 (men & women egging on);
  cheer/surge/roar one-shots blend CC0 women's/mixed cheering (#480755,
  #380398, #380400) with the Quendel male roars at equal RMS. Rejected:
  #204950 trackside race-meet recording (constant hum + PA caller under it).
  Pitch-based gender estimates are useless on shouting crowds (male shouts
  land in the female F0 range) — judge by source description/spectrogram.
  v8.14.0: dropped #480755 entirely — one woman's rising held "wooo"
  (~740→1240 Hz, >1s) read as a siren. Screen new clips for sustained tones
  (spectral-peak runs ≥0.3s in 350-1600 Hz) before using them.
  v8.36.3 (Tom: "sounds like a soccer game with rhythmic chanting"): the clips
  held stadium chants: cheer + surge open with a ~2.4s male da-da-da-DA chant
  (55-360 Hz) — cheer plays at the gates AND in the intro/interviews; roar had
  a 1s chant at 0.6-2.35s (300/520 Hz); the bed loop had sustained sung "ooo"
  notes. All five clips were re-processed (STFT: sustained-tone bins cut up to
  -22 dB, HPSS-style, loops processed circularly; plus a -54 dB band cut over
  each chant window; RMS kept equal). Screen new clips for chants: look at a
  0-1200 Hz spectrogram of the first seconds for blocky repeated bars.
  Never rip audio from broadcasts (e.g. NBC Derby on YouTube) — the repo is public

## Related project
**Derby Day betting app** — `tomkweb/derbyDay2026`, live at
tomkderby.pythonanywhere.com, branch `derby-2027-dev`. Flask/SQLite
pari-mutuel betting: guests bet on these reindeer races at Christmas
(name + PIN at /bet, teller collects cash, TV shows pools). Now called
**Who Wins?**; its Reindeer mode (9 reindeer, next-race flow, parties) is built
and live. Its CLAUDE.md lives in the DerbyDaySMS project folder.
