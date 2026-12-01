# System Architecture

Summary of the design Whiteboard (live copy: https://claude.ai/artifact/YGEKLoX56B3SCDvGgbMDZV). Design stage only; see `design-context.md` for which points are decided and which are proposals.

**In one line:** compile the game, arm the traps, release in one hop.

## Tiers

```
┌──────────────────────┐   monitoring mesh    ┌────────────────────────────┐   2.4 GHz Thread mesh    ┌──────────────────────────┐
│ Central monitoring   │◀── slow, filtered ──▶│ Stand controller (ARM Linux)│◀── status, arm, disarm ─▶│ Stand traps              │
│ - Monitoring server  │                      │ - CTM compiler              │                          │ 24 per stand, lettered   │
│   (trap health)      │                      │ - Game engine: turns,       │   868 MHz broadcast      │ - Trap C: armed turn 17, │
│ - Results & scoring  │                      │   rotation, no-birds        │──── FIRE frame (4-bit ──▶│   fire on #1             │
│   archive            │                      │ - Button / VAD → 868 TX     │     mask) / STOP         │ - Trap G: armed turn 17, │
└──────────────────────┘                      │ - Shot detector → cues      │                          │   fire on #2 and #3      │
                                              │   FIRE #2/#3                │                          │ - Others: idle / safe /  │
                                              │ - Scoring: kill/loss/no-bird│                          │   fault, heartbeat       │
                                              │ - Data reduction for uplink │                          └──────────────────────────┘
                                              └────────────────────────────┘
```

- Each stand has its own Thread network; the monitoring network carries only controllers.
- The 868 MHz channel carries only time-critical frames, one hop, no routing.

## Turn lifecycle

1. Compile turn plan from CTM.
2. Arm traps: plan + turn ID + expiry (over Thread).
3. Every trap ACKs, else block.
4. Shooter calls: button or VAD.
5. Controller sends FIRE frames: bits #1–#4 (868 MHz).
6. Score the presentation.
7. Traps report fired / not fired, disarm.

## CTM structure

- **layout**: traps, stands, each trap's cycle time
- **presentations**: throws with triggers (call · offset · after · report)
- **game**: squad size, rotation, turns, no-bird policy
- **runtime**: squad list, random seed, scores

Compiled into a trap → fire-number(s) map (sent when arming) and a controller fire schedule (kept on the stand). Same-trap throws closer than its cycle time are rejected. (Superseded in detail by the three-layer model in `ctm-spec.md`.)

## Trap safety and states

States: offline · idle · armed · cocked · low clays · fault · safe-locked

- Safe switch breaks the release drive in hardware.
- FIRE frame: 4 trigger bits + stand ID, turn ID, counter, check.
- Each frame repeated 3–5×; a trap fires once per slot per turn.
- STOP on the 868 MHz channel.

## Open questions (with current guesses)

| Question | Guess |
| --- | --- |
| Max timing skew allowed for a simultaneous pair? | Under 20 ms |
| VAD: any loud call, or a trained word like "pull"? | Any loud call, only while armed |
| Who enters scores, and on what? | Referee, on the controller's sealed buttons |
