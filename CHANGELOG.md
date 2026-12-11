# Changelog

## [2.8.0] - 2026-12-11 (batch 37)
- hardware/3d-printed-parts.md rewritten: all 28 printed mounts and parts with designer credits, download sources and a licence note (as confirmed for the video "Awesome 3D Prints for Your VPin Cabinet"); the 3 "link to add" rows resolved; non-video parts kept in their own table.
- New data/3d-printed-parts.csv (same 28 rows).
- README: status line (11 Dec), roadmap tick, "Still to add" STL row removed (done: linked, not re-hosted under the licences), repository map and Videos "coming next".
- docs/11-videos.md: the 3D prints video under "Coming next".

## [2.7.7] - 2026-12-09 (batch 34, repo review)
- README: dated "Where it stands (9 Dec 2026)" line added.

## [2.7.6] - 2026-12-01 (batch 22)
- LICENSE: copyright holder added.

## [2.7.5] - 2026-11-27
- New wiring diagram: **ARGB LEDs** (the-control-cabinet with Martafix): MX Donny data, Voltboards 1-3 and their fuses, HD matrix feeds, playfield and undercab strips, ARGB fans, MX flashers, speaker rings, MX buttons. PDF + preview in `diagrams/`; added to doc 12 and the README gallery.

## [2.7.4] - 2026-11-27
- Gear motor mounts: the 3D-printed MB70.1 Wiper motor mount (MakerWorld 210642, by TryingThingsLikeThis, CC BY-NC; print settings recorded), one per gear motor, added to the parts list, the 3D printed parts list and doc 04.

## [2.7.3] - 2026-11-27
- Gear motors: model recorded (Febi front wiper motor for the VW Transporter T3, OE 191955113A / 191955119AX, 12 V, with the listing link); gear motor 2 now installed (middle left, Bunny 2 port 10, own La Nettoyeuse). La Nettoyeuse count 4 → 5. Updated in the README, docs 02 and 04, the decision log, the points list and the parts list.
- Doc 01: gear motors moved from the 24 V mech rail row to the 12 V row (they were already listed as 12 V everywhere else).

## [2.7.2] - 2026-11-26
- README: new section 10 "Cab PC" (why, parts and prices, how it's fitted, lessons, open items), like the other build areas; sections 10-16 renumbered 11-17; scope table and architecture diagram updated for the built PC; contents link to the interior layout drawings. Doc 01 roadmap link updated.

## [2.7.1] - 2026-11-26
- Doc 13 PC build completed: why (four screens incl. a 4K 144 Hz OLED playfield, VR later), parts with prices (£3,410.24), build decisions and lessons (cooler airflow, standoffs, RAM/SSD slots, GPU bracket re-drill, machine screws for prints, cable cover first), headers and ports (DMD on USB-C), open items.
- The future topper screen is the projector (shared with the gameplay camera).
- Parts list: new Cab PC section. README: status, roadmap, documents.

## [2.7.0] - 2026-11-26
- Dedicated PC built: new doc 13 (requirements, RTX 5080 choice over 5070 Ti, VR later; BOM to come); README status, badge and roadmap.
- Videos: the PC build, the Pop Bumper Assembly Guide Part 2 (bumper flash bulbs) and the HD LED matrix Parts 1-3 added to doc 11 and the README; coming-next list; corrections policy. Doc 03 links the matrix videos.
- Shorts table (coming soon, pop bumper correction, pop bumper LEDs, real-mech assembly short, Medieval Madness topper and Pin Gulp) in doc 11 and the README.
- Bumper flash recorded as fitted; open item: check the 6.3 V AC replacement bulbs against the series resistor.

## [2.6.0] - 2026-11-26
- Interior layout drawings Rev A: eight sheets (cover and component schedule, floor plan, level 2 with the under-flipper-board inset, left, right, rear and front interiors, backbox rear interior), coded and keyed by category, not to scale. PDF, sheet PNGs and HTML source in `diagrams/interior-layout-rev-a/`.
- Doc 12: interior layout section with previews and the Stage 2 plan (3rd level, under-cab, wiring-routing set).
- README: interior layout section, roadmap (Stage 2 drawings, PC build documentation), still-to-add, repository map.

## [2.5.2] - 2026-11-16
- README §3: the unfused 24 V toy legs flagged alongside the 5 V leg, linking to doc 01.
- Doc 01: the 24 V toy legs: the known unfused-leg gap and the planned fused terminal block; what each protection layer covers (backhaul fuse, Bunny fuse, per-coil slow-blow + RUEF160, DudesCab maximum on-time); DC LC filter only if symptoms appear. From a viewer comment on the inline fuses video.

## [2.5.1] - 2026-11-11
- Doc 04: fibre yoke orientation: the factory order and its reasons (scoring-switch insulation, metal stop), the metal-on-metal return it costs, and why this cabinet fits it the other way (skirt-switch triggered, cushioned return), with the checks. Video correction reworded to match.

## [2.5.0] - 2026-11-11
- Videos: the Real-Mech pop bumper assembly guide added, with two corrections (coil wiring shown predates the diode; Bakelite piece on the other side of the bracket).
- Doc 04: pop bumper assembly note. Doc 01: branch fusing for thinner wire (addendum to the inline fuses video).

## 2026-10-29
- Diagram PDFs: co-author Martafix's email address redacted (text removed, not just covered), PDF metadata cleared, previews regenerated. Credit to Martafix kept. Repository history squashed so earlier versions no longer contain it.

## [2.4.1] - 2026-10-27
- Diagram PDFs: the author's personal email address redacted (text removed, not just covered), PDF metadata cleared, previews regenerated.

## [2.4.0] - 2026-10-27: inrush and hold corrections
- **Inrush (agreed wording):** coils pull ≈V/R at full voltage (≈6 A at 24 V; the same surge reaches 20 A+ on real machines at 50-70 V). The 15-30 A rail spikes also include the electrical and magnetic switching spikes documented when coils are pulsed and PWM'd. A shunt + scope capture is planned to separate them. References carry their voltage context.
- **Hold current:** the ≈2 A at 2 % reading was wrong. Re-test shows ≈0.1 A, so Dude's Cab PWM works as intended. Removed the 16 W heating analysis, the "non-linear fall-off" hypotheses and the bell-shaped decay description.

## [2.3.0] - 2026-10-27: corrections
- **Inrush:** the 15-30 A spikes and ≈7.2 A smoothed readings are genuine coil inrush on the 24 V rail, consistent with documented pinball behaviour when pulsing/PWMing coils. The earlier calibration-artefact and concurrent-coil explanations are removed. Real-machine references added (Pinside, Mission Pinball Framework).
- **5 V load:** gameplay draw is well below the 30 A ANL (effects and brightness settings, no sustained full white). Removed the 25-40 A estimate and the "confirm against 30 A" item.

## [2.2.0] - 2026-10-27: confirmed I/O, allocations and parts list
### Changed
- Bunny 1 and Bunny 2 outputs set from the confirmed I/O map (gear motor on Bunny 2 port 9; gear motor 2 planned on port 10).
- MX Donny: ports 6-8 HD matrix; 1-5 button/side/undercab chains, flashers, ARGB fans, speaker rings.
- Flashers: 19 MX flashers × 4 LEDs (5 commissioned, 14 for a custom topper).
- La Nettoyeuse on shaker, repeating bell, topper blower and gear motor (+ gear motor 2); none on solenoid coils. Removed the gear-motor capacitor review item.
- Shaker identified as the Stern Spike kit by PinSound; cabinet identified as Tukkari widebody.
### Added
- README photo gallery (all 12 build photos), wiring-diagram previews, and a "Still to add" list (STLs, DOF configs, custom mechanical and ARGB toys, MX/HD effect groups).
- `hardware/3d-printed-parts.md` index of STLs with links (tracking parameters removed).
- Voltboard output allocation; inputs (button boards, Brain undercab buttons, coin door interlock on DOOR); LM2577 PC-LED circuit.
- Points list rebuilt for all 32 Bunny outputs with rail, fuse, PTC, suppression and DOF notes.
- Lighting rules (chain order, LED-count bleed, star power/series data, dual-end injection), ARGB DOF combinations, wiring conventions, SSF hardware (second BST-1 planned).
- Full parts list (`hardware/parts-list.xlsx` + `.md`) with installed/planned status; old parts-list notes removed.

## [2.1.0] - 2026-10-26: merged the Grok handover documents
### Changed
- **Flipper as-built wiring:** +24 V on the **right** lug, Bunny on the **middle**, left disconnected, diode band on the right lug. The diagrams show the textbook +24 V-on-middle orientation; both are valid with one winding.
- **Fall-off wording:** 10 % is the setting everywhere; 2 % appears only as a test.
- **Fuses:** all coils on 2.5 A SB (Bunny 2 changed from 4 A since the photo); RUEF160 on all 10 playfield coils; knocker, chimes and shell bell without RUEF160 (outstanding). 12 V inline fuse 20 A; 5 V 30 A **ANL**.
- "Inrush" explained as pull-in current ≈ V/R. Bumper readings above V/R are flagged as clamp scaling/noise, and a calibration step is added.
### Added
- Fuse and PTC trial history: 2 A vs 2.5 A SB; RUEF250 rejected; RUEF185 fallback; RUEF160 chosen.
- PSU terminal strategy and wire-table guidance; distributed grounding; audio PSU isolated by design; the **unprotected 5 V direct-Voltboard leg** (safety and roadmap).
- Fliptronics EOS explanation; the flipper measurement lesson (diodes lifted).
- Arnoz board facts (Bunny limits, Max Value, General Power/"Masta Powaa", PWM frequency, Send Config/Save to Memory, no `cabinet.xml` with an MX Donny).
- VPX DOF-only settings, the Night Mode limitation and fix, the expanded 10-output DOF combo table, Mono:Feedback, Topper/Repeating Bell, MX flasher command syntax.
- Fault log: the undercab strip reversal (resolved via Arrangement), reversed diode, ARGB fan pinout, cut-strip LED count.
- PinSound shaker via a 7 V step-down; 12 V truck-fan topper blower; amps confirmed; completed build items; smoked-tape strip tint.

## [2.0.0] - 2026-10-26: restructure and corrections
### Changed
- Docs merged from 19 into 12 numbered documents, each value now in one place. README rewritten to be self-contained.
- **Flipper wiring corrected:** +24 V on the middle lug, Bunny on the right lug (power winding only), left lug disconnected. The earlier text described +24 V on the right and middle lugs.
- **Flipper fall-off clarified:** 10 % configured; holds down to 2 %; drops at 1 %.
- **5 V inline fuse:** reduced from 60 A to **30 A**.
- RUEF160 results recorded: under 10 s trip on a stuck coil, no false trips in play.
- Removed the incorrect statement that ESPHome wasn't used.
- **La Nettoyeuse corrected:** it's fitted to the topper blower, not the knocker. No coil has one; coils use a 1N4007 only. Photo renamed `topper-blower-la-nettoyeuse.jpg`.
- YouTube channel links switched to the channel-ID URL (the @handle URL 404s from GitHub).
- Diagram files renamed to kebab-case, with PNG previews; credited co-author Martafix.
### Added
- 07 Instrumentation: the ESP32 rail monitor (4 Hall clamps + DS18B20, BLE proxy), signal processing, YAML pattern, HA dashboard card, and the flipper hold test (≈6 A inrush, ≈2 A sustained at 2 %) with analysis.
- 08 Internal gameplay camera plan (Raspberry Pi + camera, HDMI to a projector as the 4th screen).
- 10 Safety (mains and earthing, fusing principles, protection layers, polarity, thermal, the 24 V audio fuse gap).
- Power budget, versions table, draft I/O points list (`data/points-list.csv`), test record, config folders for DOF, ESPHome and HA.
- Decision log rows: rail monitoring, BLE proxy, camera; 24 V audio marked for review.

## [1.0.0] - 2026-10
- Initial documentation drafted with Grok: architecture, power, Bunny/Donny, HD matrix, toys and coil protection, audio, software and DOF notes, troubleshooting, videos, diagrams, photos.
