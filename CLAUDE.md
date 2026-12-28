# EMT30205 Monitoring System Integration — course website

Interactive lecture notes for EMT30205 (Bachelor of Electrical Maintenance System,
Faculty of Electrical Engineering (FKTE)),
served by GitHub Pages at https://shukorrahim.github.io/EMT30205/. Students use it as lecture notes.

## Files
- `index.html` — course homepage. Chapters and labs are listed in the `CH` and `LABS`
  arrays in its script (marked "Edit here"). Set `href` to publish one.
- `chapter1.html`, `chapter2.html`, ... — one page per chapter.
- `lab1.html`, `lab2.html`, ... — Lab 1 is an interactive OMRON CPM1A / CX-Programmer simulation.
  Lab 3 (Timer, the module's "Lab 4") is theory only: the lecturer builds the lab tasks in Google Apps Script,
  so lab pages from Lab 3 on explain the topic and do not contain the task-sheet answers.
  Lab 5 (`lab5.html`, Counter and Timer, the same number as the module's "Lab 5") shows the conveyor task running as described, but not its
  ladder, mnemonic code or timing diagram.
  Lab 7 (`lab7.html`, Linking CX-Programmer and CX-Designer, the module's "Lab Assessment 3 (HMI 1)") teaches the link (addresses,
  integrated simulation) with its own small example (input 0.00 → output 01000); it does not show the five assessment ladders as HMI answers.
  Labs have no jargon buster and no class game.
- `game.html` — "HMI Challenge", a live Kahoot-style class game (10 Chapter 4 questions, linked from
  the Chapter 4 class game section). The lecturer hosts on the projector; students join on phones with
  a 6-character room code. Messages go through the same public MQTT brokers, AES-GCM encrypted with a
  key from the room code; the host connects to BOTH brokers so students on either one reach the game.
  Results stay only on the host computer (copy to Excel / CSV).
- `game6.html` — "IoT Challenge", the same live game with 10 Chapter 7 (IoT) questions (its own last section
  of Chapter 7, after the name wheel, at the lecturer's request). It is game.html with a new question list and its own storage keys
  (`game6-…`), so a Chapter 4 game in the same browser is not resumed by mistake.
- Class board (in `chapter9.html`, section `sb` after 9.2) — a live Padlet-like wall: students post a device or process, the sensor and the fault.
  Same MQTT servers and AES-GCM encryption as `game.html`, with a 6-character code. The lecturer's browser keeps the notes
  (localStorage `board8-host`), so it must be open to receive new ones; nothing is written into the page.
- `remote.html` — the lecturer's phone remote. Every page (homepage, chapters, labs) ends with the
  same "Phone remote (receiver)" block before `</body>`: copy it into every new page and add the new
  page to the `PAGES` list in `remote.html`. It uses public MQTT brokers (HiveMQ, EMQX fallback);
  commands are HMAC-signed with the secret in the QR code and locked to the first paired phone.

Every page is one self-contained HTML file: all CSS and JS inline, no build step.
`chapter1.html` is the style reference for every new page.

## Course plan (9 chapters) and topic owners
Each topic is taught in full in ONE chapter only. Other chapters give a one-line recap and link to it.
The lecturer's HMI source file (old chapter 4) is split into Chapters 4 and 5. The design chapter (source file 9) was moved
to Chapter 6 at the lecturer's request, so the IoT chapters are 7, 8 and 9. Their progress keys kept the old names on purpose
(`ch6-seen` = Chapter 7, `ch7-seen` = Chapter 8, `ch8-seen` = Chapter 9, `design-seen` = Chapter 6), so students keep their progress.

| Ch | Title | Owns | Links back to |
|---|---|---|---|
| 1 | Introduction to SCADA | control philosophy, SCADA parts, RTU vs PLC, alarms, what an HMI is (1.10) | – |
| 2 | Communication Protocols | protocol idea, envelope, OSI, TCP/IP, Ethernet/CSMA-CD, Modbus, IEC 60870-5, DNP3, IEC 61850/GOOSE | serial details → Ch 3 |
| 3 | Serial Communication | RS-232/422/485, differential signalling, half/full duplex, converters, nodes, wired topologies (bus, ring, star, tree), PLC networking | OSI and "what is a protocol" → Ch 2 |
| 4 | Human Machine Interface (Part 1) | HMI in the loop, input/output, architecture under the screen, evolution, industries, the 5 HMI design rules (schematic, colour, layout, values, consistency) | "what is an HMI" → Ch 1.10 |
| 5 | Human Machine Interface (Part 2) | PLC and HMI: linking ladder diagrams to HMI graphics through addresses (5.1), HMI components, HMI reading/writing PLC addresses, CX-Designer, Tutorial 1, Tutorial 2 (production counter) and Tutorial 3 (three products in three hours). No jargon buster (lecturer's choice) | design rules → Ch 4; serial link → Ch 3; work bits → Lab 2 |
| 6 | Design PLC and SCADA Systems | the 7-step design process (from the lecturer's slides), control philosophy of one project (water tank), I/O types and I/O list (CP1L addresses), analog scaling, start/stop with overload interlock, conveyor sequence, tag mapping, simulation/FAT/SAT, documents and handover, parts washer group challenge. No quiz and no jargon buster | control philosophy types, SCADA parts → Ch 1; I/O addresses → Lab 1; comms → Ch 2/3; HMI design rules → Ch 4/5; timers, counters → Labs 3, 5 |
| 7 | Introduction to the Internet of Things (IoT) | what IoT is (4 ingredients), history, sense-think-act-share loop, why IoT in monitoring (5 benefits), 5 monitoring examples, advantages/disadvantages, IoT vs IIoT. No quiz and no jargon buster (lecturer's choice) | SCADA → Ch 1 |
| 8 | IoT Architecture and Components | the 4 building blocks (sensors/actuators, devices, gateway, cloud) plus the user interface: architecture and connect-compute-communicate, sensor signals and relays, ESP32/ESP8266/Arduino/Pi table, gateway (protocol conversion, edge, buffering), D2D vs device-to-cloud, wireless comparison table (Wi-Fi, Bluetooth, Zigbee, LoRa, 4G/5G), MQTT, cloud platforms, design challenge. Running example: water tank | IoT definition → Ch 7; star topology → Ch 3 |
| 9 | IoT in Monitoring Systems | building an IoT monitoring system, running example pump motor P3: detection time vs walking rounds, what to measure (fault symptoms), ESP32 wiring and program (ThingSpeak), sampling interval and message format, choosing dashboard widgets, alarm rules (limit, delay, deadband), calibration and fault finding, SCADA with IIoT and security. No quiz and no jargon buster (lecturer's choice). No source file: written from the syllabus topics | IoT definition, IIoT → Ch 7; boards, MQTT, platforms → Ch 8; HMI design rules → Ch 4; alarms → Ch 1 |

## Style rules
- Industrial look: grey HMI-style page, Barlow / Barlow Condensed fonts, colour used mainly
  for status and alarms. Light and dark mode via the same CSS tokens and `scada-theme` key.
- System figures are dark SCADA HMI screens (`.hmi`: title bar, nav tabs, mimic, value boxes,
  alarm banner, faceplates with select-then-execute).
- Every section has something interactive. Plain, simple English with analogies; keep Malay
  terms where the lecture notes use them.
- Images: the lecturer's own slide images, freely licensed Wikimedia Commons photos with
  credits, or SVG diagrams. No watermarked or textbook-scanned images.
- Chapters 1 and 2 end with a quiz. From Chapter 3 on (and in Lab 2) the lecturer chose no
  quiz: instead a "Jargon buster" section near the end, then the class game.
- Analogy boxes (`.ana`) give the Bahasa Melayu version after the English, in italics and in brackets.
- Animations are slow enough to read, step by step with a caption, and start from the button
  press (drive them from JS, not SVG `begin` times that start at page load).
- Every chapter ends with a last section "Class game: who answers?": the
  student-name roulette wheel (copy section, CSS and script from chapter1.html). Names are
  shared across chapters in localStorage key `class-names` and are never written into the
  page (the site is public). Each chapter keeps its own `chN-pool` / `chN-picked` keys.
- Every page except the homepage links back to `index.html` in three places: "← Course homepage"
  at the top of the hero (`.hero .back`), in the desktop side menu (`.side .home`), and as the
  first item of the phone/tablet section menu (`<li class="home-m">⌂ Home</li>` in `#navlist`).
- Progress keys: Chapter 1 uses `scada-seen` / `scada-best`. New pages use their own keys
  (e.g. `ch2-seen`, `ch2-best`) and must be registered in the homepage `CH` array.

## Phones (iOS and Android)
Most students open the site on a phone. Every page must:
- Have no page-wide sideways scroll at 375 px wide.
- Keep HMI/diagram SVG text at about 8 px or larger: on phones (max-width 700px) wrap wide
  SVGs in a `.pan` container with a `min-width` so they swipe sideways, with a `.pan-hint`.
- Give touch targets at least 44 px (36 px inside HMI screens) under `@media (pointer:coarse)`.
- Use the round icon theme button below 1080 px, `theme-color` metas, and
  `-webkit-text-size-adjust:100%` (copy the "Phones and tablets" CSS block from chapter1.html).

## Workflow
Always show the lecturer what changed before pushing to GitHub.
