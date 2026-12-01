# Target Sequencer – Design Context

Status: design capture. **No code until the owner gives the go-ahead.**
Last updated: 1 Dec 2026.

## Concepts
- **Stand:** shooting pad; a shooter there can be presented targets from up to 24 traps.
- **Squad:** 2–10 shooters (usually under 7–8).
- **Turn:** one shooter's attempt at the targets.
- **Rotation:** the first shooter can rotate through the squad, or not.
- **Presentations:** singles, doubles/pairs, triples; simultaneous or following, and triples can mix the two.

## Decisions (owner)
- **Markup language:** the owner's own document calls it the Clay Target Markup (CTM); it has also been called TML in chat. It describes a game (format, stands, turns, rotation, targets, timings, randomness, scoring) and is run by a game engine on the stand controller. Either XML or JSON is possible; the owner's document prefers JSON (lighter parsers, smaller files).
- **CTM separation:** a general format (rules) file, separate from a trap map / target file that allocates traps to targets. Trap maps can be defined at layout or stand level; stand level overrides layout level.
- **Traps:** 24 per stand (reduced from 32; more than enough), identified by letters of the alphabet rather than numbers. Each stand has its own mesh, to avoid the capacity problems seen in earlier testing.
- **Monitoring:** controllers sit on a separate, slower mesh back to central monitoring. The controller filters data before sending it up.
- **Coverage:** a stand, controller and traps cover a radius of about 350 m; 2.4 GHz is practical for the mesh.
- **Controller hardware:** ARM Linux board.
- **Scoring:** in scope.
- **Release triggers:** button or voice (VAD via microphone).
- **Two radio planes:** the 2.4 GHz mesh carries monitoring, arming and disarming. A separate 868 MHz channel carries only the release ("go") signal.
- **Fire signals:** each trap is armed with the fire slot(s) it responds to. The controller sends FIRE frames in order and handles all timing; traps do not detect the report.
- **FIRE frame:** a simple data frame to the stand's traps. 4 bits are reserved as fire-sequence trigger bits (one per slot, #1–#4); setting several bits fires those slots in one frame (in theory all 4 at once). The rest of the frame is disambiguation data and a checksum.
- **Trap hardware duties:** monitor battery voltage, cycle time and cycle count; drive the release; receive 868 MHz FIRE signals.
- **Provisioning:** traps are set up one at a time. A reserved setup network is used; the controller assigns the stand's network ID and a trap letter, then the devices switch to normal mode. Each ground can use its own setup ID, so devices can't move between grounds without manual intervention.
- **Mesh choice:** Thread (Wirepas dropped because of difficulty getting an NDA with Würth).
- **Controller manual UI:** buttons select the trap or combination of traps to fire, plus a separate fire button. 24 dedicated buttons is too many, so the UI uses a graphic display with up/down select buttons.
- **Controller input constraints:**
  - No rotary knob: it is exposed to weather and rough handling.
  - No membrane keypad: even with the biggest domes it doesn't give enough tactile feedback (tested).
  - No touchscreen: not practical in the field because it frequently rains.

## Owner's CTM document (v0.2, Dec 2019) – summary
- **Domain terms:** format/discipline, game, layout, round, stand, squad, turn, rotation, cycle, move; stand loading modes: line, squadded, random (default).
- **Format tags:** Format, Name, MaxSquad (0 = line shooting), ShotTime, TurnNames, StandNames, Sequences, Show, Turn, denyLFT.
- **Target notation:** A–Z traps; `+` simultaneous; `#` report pair; `~` Rafael (successive from one trap); `Ѻ` surrender turn; `Ω` rotate squad; `dN` random delay; `pN` fixed delay; `rN` / `nN` random or nominated from a set (trailing `.` = set reduces); `tNNN` timed turn; `/` = OR. Example compact layout: S1 `AѺ,B#CѺ,D+E`.
- **Discipline rules captured:** DTL, Skeet (repeat first loss, option shot), PCSA timed autofire and truncation, Olympic trap target sets, FITASC, compact squadded vs line, nominated targets, juniors/seniors on different traps.
- **Scoring ideas:** card-based squad queueing (FIFO, rotation order on the card), keypad scoring by exception, denyLFT.

## Background: previous system
- PIC processor + XBee mesh + 433 MHz trigger channel. Controllers, traps and monitoring all shared one mesh.
- Above about 100 devices the mesh bogged down. XBee routing was limited to 40 neighbours, favoured the nearest neighbour with the strongest signal, and had no way to prioritise routing to a coordinator.

## Proposals from design review (not yet confirmed by owner)
- **CTM layering:** three layers – format (rules, authored per discipline), layout/setup (trap map and target sequences, authored per day), session (squads, cards, queue, scores, produced at runtime, not authored).
- **CTM grammar:** a formal grammar for the target notation (with precedence for `/`, `+`, `#`, `~`); ASCII symbols instead of `Ѻ`, `Ω`, `®`; explicit delimiters instead of case and trailing dots.
- **CTM flow control:** rotation, surrender and move as rules on events (turn end, stand end, cycle end) in the format, rather than symbols inside target strings.
- **CTM hardware limit:** each presentation must compile to at most 4 fire slots; define how longer flushes and timed sequences reuse slots or re-arm.
- **Trap letters:** A–Z without I and O gives exactly 24 letters and avoids confusion with 1 and 0 on the display and in conversation (alternative: plain A–X).
- **TML structure (earlier chat proposal):** layout / presentations / game / runtime. Each throw has a trigger (call, offset, after another throw, report). Seeded, logged randomness with a scope (squad, shooter or turn). No-bird policy defined in the markup. Traps referenced by letter.
- **Compile output:** a trap → fire-slot(s) arming map, sent over the mesh, plus a controller-side fire schedule.
- **Arming safeguards:** arm with turn ID and expiry; release only after every trap acknowledges; auto-disarm afterwards.
- **FIRE frame contents (suggested):** message type (FIRE / STOP) alongside the 4 trigger bits; stand ID; turn ID; frame counter; burst copy index; and a short keyed authentication code in place of a plain checksum. The 868 radio's own CRC catches corruption; the keyed code stops spoofed or replayed frames. Roughly 10–12 bytes.
- **Burst sending:** each frame sent 3–5 times; each copy carries its position in the burst so all traps fire together. A trap fires once per slot per turn.
- **Several bits in one frame:** a trap armed for more than one slot that sees several of its bits set fires once, not repeatedly. The compiler should never schedule that for a single trap.
- **Following pair from one trap:** recommended approach is arming the trap for more than one fire slot, not holding the release. Each trap reports its cycle time; the compiler rejects same-trap throws closer than that; a FIRE arriving before the trap has recocked is refused and reported as "not ready".
- **Safety:** a hardware safe switch breaks the release drive; STOP message on the 868 MHz channel; release driven by MOSFET or solid-state relay rather than a mechanical relay.
- **Provisioning safeguards:** the controller aborts if more than one device answers in the setup window. Optionally, traps detect each other in setup mode via a Bluetooth beacon. The trap signals its letter and the operator confirms.
- **Thread setup:** use separate channels per stand where possible (16 channels, 11–26); the controller chooses a quiet channel or channels are assigned per ground. 24 traps + controller fits comfortably in one Thread network.
- **Voice release risks:** gunshots, other stands and chatter. Mitigations: listen only while armed, close or directional mic, minimum call length, lockout after a shot.
- **Candidate parts:** see `hardware/trap-node-parts.csv`.
  - Thread module: Fanstel BT840X (nRF52840 with PA), Raytac MDBT50Q, or Silicon Labs MGM240P (+20 dBm).
  - 868 MHz receiver: RFM69HCW over SPI with an interrupt pin. Alternatives: SX1262 in FSK mode, CC1101.
- **Pilot option:** ESP32-H2 (or C6) with an RFM69HCW. The controller runs the OpenThread border router.
- **Controller UI ideas:** presets from the markup first, free trap selection second; stand map on the display; FIRE enabled only after every selected trap acknowledges arming.
- **Controller buttons:** a small set (about 5–6) of IP67 sealed mechanical pushbuttons, metal anti-vandal type with real snap action (not piezo), glove-friendly. Silicone rubber keypad with carbon contacts as a fallback. Audible beep on each press. Sunlight-readable display (transflective LCD rather than OLED).
- **Scoring entry:** same physical buttons as the controller (no touchscreen). After each presentation, the display shows the targets and the referee marks each one kill, loss or no-bird with the select buttons.

## Open questions
- Which 24 letters: A–X, or A–Z without I and O? (The CTM document currently allows A–Z.)
- FIRE frame: plain checksum, or keyed authentication code?
- Maximum timing skew allowed for a simultaneous pair.
- VAD trigger: any loud call, or a trained word?
- Who enters scores, and on what device? (The no-touchscreen rule applies here too.)
- Number of stands per ground, and distance from the furthest stand to central monitoring.
- Controller UI detail: how to select trap combinations quickly with a display and a few buttons.
- CTM: is the target notation the source format, or a shorthand that the desktop tool expands into structured JSON?
