# Clay Target Markup – Design Specification

Draft 0.3 · 1 Dec 2026 · builds on CTM v0.2 (Ian Molesworth, Dec 2019)

Live, editable copy: https://claude.ai/artifact/3GQeHFbAZwmGB1pNsbLDpT

## 1. Purpose and status

CTM describes how a clay shooting game is played, in JSON, so the stand controller can compile it into trap arming maps and fire schedules. This draft (0.3) restructures CTM v0.2 (December 2019) into three layers, adds a formal target grammar and defines a scoring model. It is a proposal for review: nothing here is final until the owner confirms it.

**In scope:** formats, layouts, target notation, squad flow, timing, randomness, scoring, no-bird handling, and the compile step to hardware.

**Out of scope:** the radio protocols, the controller UI and the desktop authoring tool, except where they constrain CTM.

**Conventions:**

- JSON, the owner's stated preference over XML.
- Field names in camelCase; every file carries `"ctm": "0.3"` so parsers can reject versions they don't know.
- Times in seconds as decimals, to 0.1 s resolution.
- Traps are single capital letters, 24 per stand (letter set still open: A–X, or A–Z without I and O).

## 2. Three layers

CTM is split by how often each part changes and who changes it: rules by governing bodies, layouts by the ground each day, sessions by the controller as shooting happens. v0.2 kept these together, which meant a target change could touch rule definitions.

```
 ┌─────────────────────────────┐
 │ Format                      │──┐
 │ discipline rules: squad,    │  │
 │ flow, timing, scoring       │  │      ┌──────────────────────┐      ┌──────────────────────┐
 └─────────────────────────────┘  │      │ Compiler             │ ───▶ │ Arming map           │
 ┌─────────────────────────────┐  ├────▶ │ on the stand         │      │ to traps over Thread │
 │ Layout                      │  │      │ controller; resolves │      └──────────────────────┘
 │ traps, stands, target       │──┤      │ picks and delays     │      ┌──────────────────────┐
 │ strings; usually one day    │  │      └──────────────────────┘ ───▶ │ Fire schedule        │
 └─────────────────────────────┘  │                                    │ kept on controller   │
 ┌─────────────────────────────┐  │                                    └──────────────────────┘
 │ Session (runtime)           │──┘
 │ squads, classes, seed,      │
 │ scores                      │
 └─────────────────────────────┘
```

Only the format and layout files are authored. The session is produced at runtime and holds everything that happens on the day, including the seed that makes random choices replayable.

## 3. Format file

A format file holds the rules of one discipline and nothing about which traps a ground uses on the day. It changes only when a governing body changes the rules, so it can be shared between grounds.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `ctm` | string | yes | Schema version, `"0.3"` |
| `id` | string | yes | Stable identifier, e.g. `"cpsa-compak-25"` |
| `name` | string | yes | Display name |
| `discipline` | string | yes | Discipline code: `CSP`, `ESP`, `FITASC`, `DTL`, `SKEET`, `OT`, `ABT`, `PCSA`, or a ground's own code |
| `squad` | object | yes | `min`, `max`, `standby` (true allows a waiting shooter, e.g. the 6th in compact) |
| `loading` | enum | yes | `line`, `squad` or `random` (section 6) |
| `flow` | object | yes | Event rules for rotation and moves (section 6) |
| `timing` | object | no | `shotTime`, `autoFire`, timeout actions (section 7) |
| `scoring` | object | yes | Result values, points and special rules (section 8) |
| `noBird` | object | yes | What is rethrown and who decides (section 9) |
| `events` | array | no | Sub-events making up a round, e.g. Compak 100 as four 25-target events |
| `turnNames`, `standNames` | arrays | no | Display labels only; numbers are used when absent |

Replaced from v0.2: `MaxSquad` becomes `squad.max` (line shooting is now `loading: "line"` rather than `MaxSquad: 0`); `ShotTime` moves into `timing`; `denyLFT` moves into `scoring.rules`. `Sequences` moves to the layout file, because it names traps.

```json
{
  "ctm": "0.3",
  "id": "cpsa-compak-25",
  "name": "Compak Sporting 25",
  "discipline": "CSP",
  "squad": { "min": 1, "max": 6, "standby": true },
  "loading": "squad",
  "flow": { "onTurnEnd": "nextOccupiedStand", "onCycleEnd": "moveRight" },
  "timing": { "shotTime": 10.0, "onTimeout": "warn" },
  "scoring": { "values": { "kill": 1, "loss": 0 }, "rules": [] },
  "noBird": { "rethrow": "presentation", "decidedBy": "referee" },
  "turnNames": ["Singles", "Report pair", "Simultaneous pair"]
}
```

## 4. Layout file

A layout file says which traps a ground uses and what each stand presents, for one format, usually for one day. It names its format by `id`, so changing the day's targets never touches the rules.

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `ctm` | string | yes | Schema version |
| `id`, `name` | string | yes | Identifier and display name |
| `format` | string | yes | `id` of the format file it plays |
| `traps` | object | yes | Trap letter → `{ name, cycleTime }`; `cycleTime` in seconds, overridable by what the trap reports |
| `sets` | object | no | Named target sets for random or nominated selection, layout-wide (e.g. `"s1": "ABCD"`) |
| `keys` | object | no | Trap map for the controller's manual selection; a stand's own `keys` override it (v0.2 rule kept) |
| `stands` | array | yes | One entry per stand, in loading order |
| `variants` | object | no | Named alternatives for a class of shooter, e.g. juniors on different traps |

Each stand holds:

- `id` and optional `name`.
- `traps`: the letters this stand may fire. The compiler rejects any other letter.
- `sets`: stand-level sets, overriding layout sets of the same name.
- `turns`: an array, one entry per turn, each `{ "name"?, "seq": "<target string>", "count"? }`. `seq` uses the grammar in section 5. `count` repeats or limits the turn (e.g. five targets drawn from a set).

**Variants** replace whole stands' `turns`, never parts of a string, so a junior layout reads as plainly as the senior one. The controller picks the variant from the shooter's class in the session.

```json
{
  "ctm": "0.3",
  "id": "compak-2026-12-06",
  "name": "Saturday Compak",
  "format": "cpsa-compak-25",
  "traps": {
    "A": { "name": "Left crosser" }, "B": { "name": "Teal" },
    "C": { "name": "Rabbit" },      "D": { "name": "Driven" },
    "E": { "name": "Quartering" }
  },
  "stands": [
    { "id": "1", "traps": "ABCDE",
      "turns": [ { "name": "Singles", "seq": "A" },
                 { "name": "Report pair", "seq": "B#C" },
                 { "name": "Simultaneous pair", "seq": "D+E" } ] }
  ],
  "variants": {
    "junior": { "stands": { "1": { "turns": [ { "seq": "A" }, { "seq": "C" }, { "seq": "D>E" } ] } } }
  }
}
```

## 5. Target notation

The v0.2 target strings are kept as the authoring form, in ASCII, with a defined precedence and with all squad flow moved out to the format file. A `seq` string describes only what one shooter is presented in one turn.

**Operators, tightest first:**

1. `+` simultaneous: one release instant. `D+E`.
2. `#` on report, and `>` following after a delay: left to right. `B#C`, `D>[1.5]E`.
3. `/` choice: one alternative is shot, chosen by nomination unless the turn sets `"choose": "random"`.

Parentheses group. So `E#F/A+B` reads `(E#F) / (A+B)`.

**Grammar (EBNF):**

```
choice   = sequence , { "/" , sequence } ;
sequence = release , { link , release } ;
link     = "#" | ">" ;
release  = [ delay ] , unit , { "+" , unit } ;
unit     = trap , [ "~" ] | pick | "(" , choice , ")" ;
pick     = ( "rnd" | "nom" ) , "(" , set , [ "," , "once" ] , ")" ;
delay    = "[" , seconds , [ ".." , seconds ] , "]" ;
trap     = "A" | "B" | ... ;        (* only the stand's traps *)
set      = "s" , digit , { digit } ;
seconds  = digit , { digit } , [ "." , digit ] ;
```

- A delay before a release counts from the previous release, or from the call for the first one. `[2]A` is A two seconds after the call; `[1..3]A` is a random 1–3 s.
- `>` with no delay uses the format's `timing.followDelay`.
- `A~` is shorthand for `A#A`: a second target from the same trap on report. The compiler checks the trap's cycle time (section 11).
- Whitespace is ignored. Keywords are lowercase words with parentheses, so they can't be mistaken for trap letters.

**v0.2 to v0.3:**

| v0.2 | v0.3 | Meaning |
| --- | --- | --- |
| `A`–`Z` | unchanged | Trap letter |
| `+`, `#`, `~` | unchanged | Simultaneous, on report, same trap twice |
| `/` | unchanged, lowest precedence | Choice |
| `d3` | `[1..3]` before the release | Random delay |
| `p3` | `[3]` before the release | Fixed delay |
| `r1` / `r1.` | `rnd(s1)` / `rnd(s1, once)` | Random from a set; `once` removes it from the set |
| `n2` / `n2.` | `nom(s2)` / `nom(s2, once)` | Nominated from a set |
| `tNNN` | turn field `timeLimit` | Timed turn |
| `Ѻ` (surrender), `Ω` (rotate) | format `flow` rules | Squad flow, section 6 |
| `s1`, `®` | dropped | Not defined in v0.2 |

## 6. Squad flow

Who shoots next, and where, is decided by rules in the format's `flow` object that fire on four events, instead of symbols inside target strings. The session layer tracks the state; the format only states the rules.

**Loading modes** (`format.loading`):

- `line`: each shooter or squad starts at the first stand and works through in order, then leaves. New shooters can enter behind them.
- `squad`: every stand is loaded and the live stand passes across the occupied stands (compact, DTL).
- `random`: a shooter or squad picks any stand not yet shot (English Sporting; the v0.2 default).

**Events and actions:**

| Event | When it fires | Allowed actions |
| --- | --- | --- |
| `onTurnEnd` | One shooter finishes one turn | `nextShooter`, `nextOccupiedStand`, `sameShooter` |
| `onCycleEnd` | Every live shooter has shot the current turn | `nextTurn`, `moveRight`, `rotateSquad` |
| `onStandEnd` | A shooter or squad finishes every turn on a stand | `moveRight`, `moveFree`, `rotateSquad`, `leave` |
| `onRoundEnd` | All stands done | `finish`, `nextEvent` |

- `nextOccupiedStand` keeps the v0.2 compact rule: pass to the next occupied stand to the right, wrapping to the leftmost occupied stand.
- `rotateSquad` moves the first shooter to the back. It replaces `Ω`, `StandRotation` and `TurnRotation`, which become rotation on `onStandEnd` or `onCycleEnd`.
- `nextShooter` replaces `Ѻ` (surrender turn).
- An event can list several actions, applied in order: `"onStandEnd": ["rotateSquad", "moveFree"]`.

**Typical settings (illustrative, to be checked against each rulebook):**

| Discipline | `loading` | `onTurnEnd` | `onCycleEnd` | `onStandEnd` |
| --- | --- | --- | --- | --- |
| Compak, squadded | `squad` | `nextOccupiedStand` | `nextTurn` | `moveRight` |
| Compak, line | `line` | `sameShooter` | — | `moveRight` |
| English Sporting | `random` | `nextShooter` | — | `rotateSquad`, `moveFree` |
| Skeet | `line` | `nextShooter` | — | `moveRight` |
| DTL | `squad` | `nextOccupiedStand` | `nextTurn`, then `moveRight` after five targets | — |

Retired, disqualified and standby shooters are session events, not flow rules: section 9 says how the flow skips or admits them.

## 7. Timing and randomness

Every time limit states what happens when it runs out, and every random choice comes from a logged seed, so any turn can be replayed and audited.

**Timing** (`format.timing`; a turn may override any field):

| Field | Meaning |
| --- | --- |
| `shotTime` | Seconds from the turn going live to the call (v0.2 `ShotTime`) |
| `warnAt` | Seconds before a limit at which the controller beeps a countdown |
| `onTimeout` | `warn`, `loss` (score the presentation as lost) or `noBird` |
| `followDelay` | Default gap for `>` when the string gives none |
| `autoFire` | Interval in seconds: after the call, the turn's releases fire automatically at this spacing (PCSA's 4 s); the compiler expands it into `>[4]` links |
| `timeLimit` | Seconds for the whole turn (v0.2 `tNNN`), with its own `onTimeLimit` action |

**Randomness:**

- The controller seeds a pseudo-random generator for each session and logs the seed with the scores.
- `random.scope` in the format decides who shares a draw: `squad` (every member gets the same targets that turn; the default, as it is fairest), `shooter`, or `turn`.
- Random delays and `rnd()` picks are resolved before arming, so the fire schedule is fixed when the traps are armed. The display never shows the resolved choice before release.
- `once` sets are exhausted within the same scope: with `squad` scope, a target removed for one shooter is removed for the squad's draw.
- `/` choices default to nomination: the referee enters the shooter's pick on the controller before arming.

## 8. Scoring

Every released target gets exactly one result, recorded against the turn it was armed for; totals, special rules and points are worked out from those results, never typed in.

**Results:** `kill`, `loss`, `noBird` (rethrown, section 9) and `void` (thrown in error, not counted).

**Format fields** (`format.scoring`):

| Field | Meaning |
| --- | --- |
| `values` | Points per result, e.g. `{ "kill": 1, "loss": 0 }` |
| `barrels` | `1` or `2`; with `2`, a single target can be a first- or second-barrel kill, each with its own value |
| `entry` | `byException`: the referee marks only `losses` (or only `kills`); the rest default |
| `rules` | Discipline rules, below |

**Rules carried over from v0.2:**

- `denyLostFirst` (v0.2 `denyLFT`, a PCSA rule): in a pair, the first target must be scored before the second, so entry runs hit/hit, hit/miss, miss/miss, as v0.2 describes.
- `repeatFirstLoss` with `count` (Skeet: `1`; `0` = repeat until hit).
- `optionShot` with `atScore` (Skeet: when a full round is hit, the shooter nominates an extra target to make 25).
- `truncate`: `auto` or `manual`, ending a PCSA round when nobody can match the leader.

**Corrections:** the referee can change a result until the next presentation is armed. Any later change needs a reason and is logged with who made it and when.

**Score record** (session layer, one line per target):

```json
{ "session": "2026-12-06-sat", "shooter": "S014", "stand": "3", "turn": 2, "presentation": 117, "target": 1, "trap": "C", "result": "kill", "barrel": 1, "at": "2026-12-06T10:42:17", "by": "ref-02" }
```

`presentation` is the same turn ID that was armed and fired, so every score traces back to what the traps actually did.

## 9. No-birds, retirements and disqualifications

A no-bird policy says what is rethrown and who decides; because traps report "armed, not fired", the controller can propose a no-bird itself and the referee confirms it.

**`format.noBird`:**

| Field | Values | Meaning |
| --- | --- | --- |
| `rethrow` | `presentation`, `target`, `none` | Rethrow the whole pair or triple, only the affected target, or nothing |
| `decidedBy` | `referee`, `auto`, `both` | `auto` acts on trap reports alone; `both` proposes from trap reports and waits for the referee |
| `causes` | list | Reasons offered on the display, e.g. `broken`, `wrongTarget`, `quickPull`, `slowPull`, `balk`, `trapFault` (DTL causes from v0.2) |
| `maxRethrows` | number | After this many, the presentation is recorded as `void` and the referee is alerted |

A rethrow re-arms the same traps under a new turn ID, so the rethrown targets score separately from the failed attempt.

**Session events** (entered on the controller, not authored):

- **Retire:** the shooter's results so far stand and are marked retired. The flow skips their squad position or stand from the next turn.
- **Disqualify:** as retire, with the results flagged DQ.
- **Standby joins:** in a squadded format with `standby: true`, the waiting shooter takes the first stand that comes free.
- **Late entry:** allowed only with `loading: line`, at the first stand.

## 10. Compiling to the traps

Each turn compiles to two things: an arming map sent to the traps over Thread, and a fire schedule the controller keeps. A trap only ever learns which fire slots (#1–#4) it answers to; all timing stays on the controller.

**Steps for each turn:**

1. **Resolve:** pick the shooter's variant, then settle every `rnd()`, `/` choice and random delay from the session seed. Expand `autoFire` into `>` links.
2. **Flatten** the string into release instants: each instant is a set of traps released together, with its trigger (call, a delay after the previous instant, or on report).
3. **Allocate slots:** the first instant gets #1, the next #2, and so on. Traps released together share a slot.
4. **Arming map:** for each trap, its turn ID, its slot or slots, and an expiry time.
5. **Fire schedule:** for each slot, its trigger. The controller sends a FIRE frame with that slot's bit set when the trigger occurs.
6. **Arm, then wait** for every trap in the map to acknowledge before the turn goes live.

**Examples:**

| `seq` | Arming map | Fire schedule |
| --- | --- | --- |
| `A` | A: #1 | #1 on call |
| `D+E` | D: #1, E: #1 | #1 on call |
| `B#C` | B: #1, C: #2 | #1 on call, #2 on report |
| `D>[1.5]E` | D: #1, E: #2 | #1 on call, #2 1.5 s later |
| `A~` | A: #1 and #2 | #1 on call, #2 on report; needs A's cycle time under the report gap |
| `A#B+C` | A: #1, B: #2, C: #2 | #1 on call, #2 on report |

**More than four instants** (long flushes, PCSA's five timed targets): the compiler splits the turn into arming windows of up to four instants each. The controller re-arms for the next window in the gap after the last FIRE of the current one, and the compiler rejects the turn if that gap is shorter than the stand's measured re-arm time.

## 11. Validation

The desktop tool and the controller run the same checks, so a layout that loads on the desktop also loads at the stand. Errors stop a file loading; warnings are shown and the file still loads.

**Errors:**

- Unknown `ctm` version, or a layout naming a format that isn't loaded.
- A `seq` string that doesn't parse, or names a trap outside its stand's `traps`.
- One trap asked to throw twice closer than its `cycleTime` (including `A~` and `A+A`).
- More than four release instants in one arming window, or a re-arm gap shorter than the stand's measured re-arm time.
- A `once` set drawn more times than it has targets, within its random scope.
- A flow action that doesn't fit the loading mode, e.g. `moveFree` with `squad` loading.
- A variant naming a stand that doesn't exist; `squad.min` above `squad.max`.

**Warnings:**

- Traps or sets defined but never used.
- A stand with no turns.
- `/` alternatives with different numbers of targets, so scores aren't comparable between shooters.
- A round's total targets differing from the format's stated total (e.g. a Compak event that isn't 25).

## 12. Worked examples

Three cases from v0.2, rewritten in v0.3, show that the layered form covers squadded rotation, discipline scoring rules and timed random sequences.

**Compak, five stands (the v0.2 table).** The format from section 3 supplies the flow; the layout carries only targets:

```json
"stands": [
  { "id": "1", "traps": "ABCDE", "turns": [ {"seq": "A"}, {"seq": "B#C"}, {"seq": "D+E"} ] },
  { "id": "2", "traps": "ABCDE", "turns": [ {"seq": "B"}, {"seq": "C#D"}, {"seq": "E+A"} ] },
  { "id": "3", "traps": "ABCDE", "turns": [ {"seq": "C"}, {"seq": "D#E"}, {"seq": "A+B"} ] },
  { "id": "4", "traps": "ABCDE", "turns": [ {"seq": "D"}, {"seq": "E#A"}, {"seq": "B+C"} ] },
  { "id": "5", "traps": "ABCDE", "turns": [ {"seq": "E"}, {"seq": "A#B"}, {"seq": "C+D"} ] }
]
```

The v0.2 `Ѻ` after each single and report pair is now `onTurnEnd: nextOccupiedStand` in the format, so the strings hold targets only.

**Skeet scoring rules.** All of it lives in the format:

```json
"scoring": {
  "values": { "kill": 1, "loss": 0 },
  "rules": [
    { "rule": "repeatFirstLoss", "count": 1 },
    { "rule": "optionShot", "atScore": 24 }
  ]
}
```

**PCSA timed sequence.** v0.2 wrote `r1.d4r1.d4r1d4.r1d4.E` with `AutoFire: 4` and set 1 = `ABCD`:

```json
"sets": { "s1": "ABCD", "s3": "IJ", "s4": "EFGHK" },
"turns": [
  { "name": "Timed five", "autoFire": 4.0,
    "seq": "rnd(s1, once) > rnd(s1, once) > rnd(s1, once) > rnd(s1, once) > E" },
  { "name": "Nominated", "seq": "nom(s3, once) / nom(s4)" }
]
```

- The timed five has five release instants, so it compiles to two arming windows (four, then one). The controller re-arms in the 4 s gap before the fifth target.
- v0.2 placed the reducing `.` inconsistently in that string; this version assumes all four draws exhaust the set (A, B, C and D once each). To confirm.
- The nominated turn matches v0.2's `n1./n2` idea: one pick from either set, where set 3 targets can be chosen once only.

## 13. Open questions

- [ ] Is the `seq` string the stored form, or shorthand the desktop tool expands into structured JSON? This draft stores the string.
- [ ] Trap letter set: A–X, or A–Z without I and O?
- [ ] Do the flow defaults in section 6 match each rulebook (Compak, ESP, FITASC, Skeet, DTL, OT)?
- [ ] PCSA timed five: do all four set-1 draws exhaust the set?
- [ ] Shoot-offs and ties: a separate format referenced from `events`, or a mode of the same format?
- [ ] Classes and handicaps: in scoring, or only in the session for results?
- [ ] "Snooker-style" points per target (v0.2 ToDo): per-trap values in the layout?
- [ ] Naming: CTM throughout, or TML?
