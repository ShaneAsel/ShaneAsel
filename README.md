I build software across iOS, macOS, the web, and AI infrastructure. Most of my work lives in private repositories, but I've put together a few things here that show how I approach building software.

I'm particularly interested in distributed systems, native applications, developer tooling, and the intersection of AI and traditional software engineering.

## Reps

[My Reps](https://apps.apple.com/us/app/my-reps/id6762822537) is a fitness platform I designed, built, and shipped for iOS. It's the largest independent software project I've taken on, spanning everything from the native application and local persistence layer to the cloud infrastructure and social backend.

The platform includes workout programming, live training sessions, progression tracking, nutrition logging, recovery analytics, wearable integrations, and social workout sharing.

<p align="center">
  <a href="./assets/reps/iphone-workout.webp"><img src="./assets/reps/iphone-workout.webp" width="32%" alt="Logging 185 lb for six reps on the bench press, with two of four sets complete"></a>
  <a href="./assets/reps/iphone-records.webp"><img src="./assets/reps/iphone-records.webp" width="32%" alt="Personal records for bench press, incline press, barbell row and lat pulldown"></a>
  <a href="./assets/reps/iphone-home.webp"><img src="./assets/reps/iphone-home.webp" width="32%" alt="Home with a Prime score of 86 and the scheduled Push workout"></a>
</p>

[Reps 1.2.2 preview · View all eight iPhone screenshots](./reps.md#screenshots)

A significant portion of the engineering lives underneath the interface.

- **Offline-first architecture.** Workouts are persisted locally with SwiftData and synchronized with Firestore when connectivity returns. The sync engine handles interrupted uploads, concurrent edits, and growing training histories.
- **Workout lifecycle management.** Active sessions survive backgrounding, device locks, and unexpected termination. Live Activities and App Intents allow users to interact with workouts directly from the Lock Screen and Dynamic Island.
- **Health and wearable integrations.** HealthKit, Bluetooth heart-rate monitors, and Oura provide data for on-device recovery calculations and longitudinal training analysis.
- **Backend infrastructure.** TypeScript Cloud Functions handle social interactions, workout publishing, notifications, and account-level operations.
- **Data integrity and privacy.** Workout persistence, synchronization, and social publishing have separate responsibilities. A failed upload shouldn't cost someone their workout, and a successful sync shouldn't override their privacy preferences.

One of the more interesting challenges has been maintaining consistency across the local database, background processes, Lock Screen interactions, and cloud services, each of which can operate independently and fail at different points.

The application is closed source, but I've documented several of the architectural decisions and tradeoffs behind it.

[App Store](https://apps.apple.com/us/app/my-reps/id6762822537) · [Engineering case study](./reps.md)

## [RepairBench](https://github.com/ShaneAsel/repairbench)

An exploration of how AI agents can interact with software through structured tools and shared application state.

RepairBench gives a person and an AI agent access to the same interactive 3D diagnostic workspace. The agent can inspect components, visualize mechanical movement, propose diagnostic tests, and update hypotheses based on evidence supplied by the user.

I built it to explore WebMCP, dynamic tool registration, and the separation of responsibilities between an agent and a human operator.

The implementation includes context-dependent tool availability, structured observation requests, evidence-backed hypothesis updates, and explicit boundaries around actions that require human input.

**Built with** TypeScript, React, Three.js, Zustand, and WebMCP.

[Interactive demo](https://shaneasel.github.io/repairbench/#/demo/y-axis) · [WebMCP implementation](https://github.com/ShaneAsel/repairbench/tree/main/src/webmcp) · [Contract tests](https://github.com/ShaneAsel/repairbench/blob/main/tests/webmcp.test.ts)

[![RepairBench diagnostic workspace](https://raw.githubusercontent.com/ShaneAsel/repairbench/main/docs/workbench.png)](https://shaneasel.github.io/repairbench/#/demo/y-axis)

## [Last Delivery](https://github.com/ShaneAsel/last-delivery)

You have ten seconds to draw a ramp. Everyone in the lobby jumps at once, and a truck that barely catches the far side can still tip backward into the gap.

I built the game around a single shared lobby using WebSockets and a Cloudflare Durable Object. Before each round, the server tests 2,048 ramps on a generated course and checks that players can clear it with the phone controls. The server and browser use the same physics to score each jump and show where the truck landed.

[Play Last Delivery](https://jump.asel.one/) · [Source code](https://github.com/ShaneAsel/last-delivery) · [Course generator](https://github.com/ShaneAsel/last-delivery/blob/main/generator.js) · [Landing physics](https://github.com/ShaneAsel/last-delivery/blob/main/public/game.js)

[![A yellow truck and ramp alongside other players’ drawings in Last Delivery](./assets/last-delivery.png)](https://jump.asel.one/)

## Engineering notes

- [SoftCut · When an AI video editor should refuse to undo a cut](./softcut.md) — How I handle interrupted writes and protect manual edits made after an agent changes a timeline.
- [Public Folder](https://agents.asel.one/) · [What one agent should know about another agent's answer](./public-folder.md) — How I pass sources, confidence and uncertainty between agents over REST and MCP.
- [Harbor · Why “bicycle” found “motorcycle maintenance” and missed “cycling routes”](./harbor.md) — A small experiment with on-device search and the limits of tuning a similarity threshold.
- [Roadtrip Buddy · Why the car on the iPad never drives backward](./roadtrip-buddy.md) — How a paired iPhone and iPad handle detours, changing arrival times and milestones that should only happen once.

## Other projects

### [Patreon Theater](https://github.com/ShaneAsel/patreon-theater)

A published Chrome extension that introduces theater and cinema viewing modes to Patreon. It works with the existing video player and comment system, preserving playback, navigation, and unsent drafts while dynamically restructuring the page.

[Chrome Web Store](https://chromewebstore.google.com/detail/patreon-theater/jikfekglhehljnhbblccebbefkcnkcck)

### [Slipcover Studio](https://github.com/ShaneAsel/slipcover-studio)

A browser-based design tool for creating printable physical media packaging. Supports nine formats, with dimensionally accurate layouts, configurable artwork, and print-ready exports.

[Open the editor](https://shaneasel.github.io/slipcover-studio/)

### [Wallframe](https://github.com/ShaneAsel/Wallframe)

A native macOS wallpaper utility that handles image cropping and rendering independently for each connected display, accounting for different resolutions and aspect ratios.

### [LongShot](https://github.com/ShaneAsel/LongShot)

A native macOS screenshot utility that captures full-length webpages by coordinating browser automation, viewport scrolling, screen capture, and pixel-level image stitching.

### [StorageBar](https://github.com/ShaneAsel/StorageBar)

A lightweight macOS menu bar application for monitoring storage utilization across internal, removable, and network volumes.

---

## How I work

I use AI extensively throughout my development workflow, particularly for exploring implementations, reviewing changes, building test coverage, and investigating unfamiliar systems.

I'm also interested in building the infrastructure that makes those workflows reliable. Agent tooling, context management, structured tool contracts, evaluation, and human oversight are areas I spend a lot of time thinking about.
