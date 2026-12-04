# AIAnalyze UI brief: "Inside your PC" (for Lovable)

This brief asks Lovable for a **new visual design only**. The app's logic, data and tests already exist in the UI repository and stay as they are. The goal is that opening AIAnalyze feels like stepping inside your own computer: you see its real parts, they move with real readings, and problems appear on the part where they happen.

Read with `docs/ui-brief-for-lovable.md`: its section 2 (hard constraints), the endpoint shapes in sections 4 and 6–6c, and `ui-fixtures.json` all still apply. Nothing in the API changes for this design.

---

## 1. How to work (read first)

- **Repository:** `Jayet95/AIAnalyze-UI`. Start from the branch **`merge-assistant-home`** and push your work to a new branch **`design-inside-a-pc`**. Never push to `main`.
- **Design only.** Do not change these files, except to fix a compile error or for the tool name in section 4.4 (list any such change in your report):
  - `src/features/aianalyze/api.ts`, `types.ts`, `rules.ts`, `assistant-rules.ts`, `use-pc.ts`
  - the `useChat` hook in `chat.tsx`
  - `ui-fixtures.json` and all `*.test.ts` files
- **New code goes in** `src/features/aianalyze/board/` (components) and the stylesheet. Pure helpers (for example "which part does this issue belong to") go in a new `board-rules.ts` with a `board-rules.test.ts`, so they can be tested without a browser.
- **No new endpoints, no new fields.** If the design needs data the API doesn't have, draw the honest empty state and list the need in your report. Never invent a value.
- **Preview:** Lovable can't reach the PC, so use mock mode (`?mock=1`), which loads `ui-fixtures.json`.
- **Report back:** the branch name, the list of files changed, any file from the "do not change" list you had to touch and why, and any data you wished you had.

---

## 2. Prompt to paste into Lovable

> Redesign the AIAnalyze desktop UI as an immersive "inside your PC" experience. Work on a new branch `design-inside-a-pc` created from `merge-assistant-home`, and keep all data fetching, chat logic and tests unchanged (see `docs/ui-brief-inside-a-pc.md` in the main AIAnalyze repository for the full brief, which I'll paste below).
>
> The home screen is a large, dark, top-down **motherboard** drawn in SVG, showing this PC's real parts: CPU socket with its cooler, the graphics card with its actual number of fans, RAM sticks in their real slots (empty slots outlined), drives, the AIO pump if there is one, and the case fans. Every animation follows a real reading: fans spin at their real speed, traces glow with real load, parts tint with real temperature. Problems appear on the part they belong to. The AI assistant is a chip on the board; clicking it, a part, or a problem opens the conversation. While a game runs, the board dims to a cockpit view with FPS, GPU and CPU only.
>
> Constraints: static Vite build, hash routing, relative same-origin API calls, mock mode with `?mock=1`, no runtime internet requests, bundle under 2 MB, no WebGL or 3D libraries (SVG and CSS only), respect `prefers-reduced-motion`, WCAG AA contrast, full keyboard use.

---

## 3. The concept

**One idea: the computer is the interface.** Not a dashboard about the PC, but the PC itself, seen from the inside with the side panel off. Everything the app knows sits on the part it's about.

**Principles**

1. **Real, not decorative.** Every moving or glowing thing is driven by a real reading from the API. When a reading is missing, the part stays still and grey with a small "no reading" note. A fan never spins without RPM data.
2. **Problems live where they happen.** A hot GPU glows on the GPU. A drive filling up shows on the drive. Problems that belong to no single part (Windows crashes, updates) go to a **"Windows" chip** on the board.
3. **Calm when healthy.** A healthy PC is dark, quiet and slow: soft breathing light, slow fans at idle. Color and motion increase only when something needs attention.
4. **The verdict is still first.** The top of the screen still says it in words ("Your PC looks healthy", "2 things to look at"). The board shows *where*, the words say *what*.
5. **Zoom, don't navigate.** Clicking a part zooms the camera into it (a smooth scale and pan of the SVG) and opens its detail panel. Escape or "Back to board" zooms out. Tabs are a secondary way in, not the main one.

---

## 4. Screens

### 4.1 Board (home, `#/`)

Replaces the current Assistant tab as home. Layout on a wide window: the board takes about two thirds; the **chat is docked on the right** (the existing `ChatPanel`). Below 1100 px the chat becomes the drawer (existing `ChatDrawer`).

**Above the board, one line:** the verdict headline from `/api/assistant/overview` (`headline`, tone from `verdictTone(verdict)`), the status chips from `statusChips(overview)` and "Updated 3 s ago".

**On the board** (top-down, motherboard dark green-black or near-black PCB with faint copper traces; parts in proportion, not to scale):

| Part | Data | What it shows |
|---|---|---|
| **CPU** (socket + cooler) | `/api/specs` (name), `/api/live` last point (`CPU °C`, `CPU %`, `CPU W`), overview `now.cpuTemp/cpuLoad` | Name on the heat spreader. Temperature as a tint of the cooler (cool blue → amber at 85 °C → red at 95 °C). Load as glow along the traces leaving the socket. |
| **Cooler** | `/api/cooling`: `coolingType`, `pumps`, `systemFans` named CPU | `Liquid`: a pump block on the CPU with tubes to a radiator at the board edge, liquid flowing at a speed that follows pump RPM. `Air`: a tower fan over the CPU. `Unknown`: the bare socket with a small "cooling not detected" note. |
| **Graphics card** | `/api/cooling.gpus[]` (`name`, `fanCount`, `fans[].rpm/percent`, `zeroRpm`), `/api/live` (`GPU °C`, `GPU %`, `GPU MHz`) | A long card in the PCIe slot with exactly `fanCount` fans. Each fan spins at a rate that follows its `percent` (static when `rpm` is 0; when `zeroRpm`, show "Fans resting (normal when cool)" in grey). Card tint follows temperature (amber 83 °C, red 93 °C). |
| **RAM** | `/api/memory` (`totalSlots`, sticks with `slot`, `capacityGb`, `type`, `configuredSpeedMts`, `channel`), overview `now.memoryPercent` | `totalSlots` slots in a row next to the CPU. Installed sticks filled, labeled "16 GB DDR5"; empty slots outlined. Fill level of light on the sticks follows memory use. Sticks on the same channel share an edge color. |
| **Drives** | `/api/health` → `report.drives` | M.2 drives as small sticks on the board, others as drive bays at the edge, each with a thin free-space bar. |
| **Case fans** | `/api/cooling.systemFans` (not the CPU fan) | Fans along the board's edge, spinning at their real speed. |
| **Assistant chip** | `/api/chat/status`, overview | A distinct chip (logo, soft pulse) near the chipset. Clicking it focuses the chat input. While the assistant runs a tool step, a light pulse travels from the chip to the part that step is about (see 4.4). |
| **Windows chip** | Health checks and trends that belong to no part | A small chip labelled "Windows" (crashes, updates, services, uptime). |

**Problem markers.** Each item in `overview.items` gets a marker on its part: a small badge with the severity color, and the part's outline pulses gently for `Warning`, more strongly for `Critical`. A `● LIVE NOW` item (`source: "live"`, `active: true`) has a live dot. Hovering or focusing a marker shows the title and detail; the marker's **Ask** button sends `item.question` (the existing `ask()`). Ended live items (`active: false`) show only in the part's detail panel, not on the board.

**Which part an item belongs to** (put this in `board-rules.ts` as `partFor(item)`, with tests):

| Item id | Part |
|---|---|
| `cpu-hot`, `cpu-busy`, `temp-rise-cpu`, `cpu-hogs` | CPU |
| `gpu-hot`, `gpu-throttle`, `gpu-busy`, `temp-rise-gpu`, `display-driver` | Graphics card |
| `memory-full`, `memory` | RAM |
| `disk-space`, `disk-health`, `drive-filling-*` | Drives (the drive whose letter ends the id, else all drives) |
| `fps-drop`, `fps-decline-*` | Graphics card, and shown in game mode |
| `battery` | Windows chip (laptops) |
| anything else (`crashes`, `crashes-rising-*`, `hardware-errors`, `app-crashes`, `services`, `updates`, `uptime`, unknown ids) | Windows chip |

Ids may gain suffixes later, so match by prefix and fall back to the Windows chip.

**Below the board:** the "What I'm watching" list (existing items, same order) as a compact strip, so every problem is also reachable as text for screen readers and keyboard users.

### 4.2 Part detail (zoomed in)

Clicking a part zooms into it and opens a side panel (on the left of the chat, or over the board on narrow windows). Routes: `#/part/cpu`, `#/part/gpu`, `#/part/ram`, `#/part/drives`, `#/part/cooling`, `#/part/windows`.

Each panel reuses existing content, restyled:

- **CPU:** name and cores from `/api/specs`; live tiles and the temperature and load charts from `/api/live` (CPU series only); CPU-related items.
- **Graphics card:** name and driver from `/api/specs`; fan rows from `/api/cooling`; GPU charts from `/api/live`; GPU items.
- **RAM:** the existing slot map and the "Memory setup" check from `/api/memory`.
- **Drives:** free space per drive and the disk checks.
- **Cooling:** the full existing Cooling card (`coolingTypeReason` in small text).
- **Windows:** all Health checks not shown on another part, with **Check now** (the existing behaviour), plus Windows and System info from `/api/specs`.

Every panel has **Ask about this part**, which prepares a question such as "Is my graphics card OK?" in the chat.

### 4.3 Game mode (automatic)

When `overview.playing` is not null, the board dims (other parts at about 30% opacity) and a cockpit overlay appears over it: the game name, FPS large (`playing.fps`), and two gauges for GPU and CPU (temperature and load). Live issues still appear, as a slim banner at the top of the overlay. A "Show the board" button turns the overlay off until the next game. Respect that games are often running full-screen: keep this view light (no heavy animation; at most one update per 2 s).

### 4.4 The assistant on the board

- The chat keeps its current behaviour: tool steps ("Searching the Event Log…") with a spinner turning into a check mark, streamed answers, feedback buttons.
- **New, visual only:** while a tool step is running, light travels along a trace from the assistant chip to the part it's about, and that part glows softly until the step is done. Map tool names to parts in `board-rules.ts` (`partForTool(name)`): `get_sensor_history` → CPU and graphics card, `get_live_status` → CPU and graphics card, `get_health_checks` and `search_event_log` → Windows chip, `get_system_info` → the whole board, `list_sessions` / `get_session_details` → graphics card, `get_issues_and_trends` → every part with a marker. Today `api.chat` passes only the step's label to `onTool`, although `parseSseEvent` already returns both `name` and `label`. This is the one allowed logic change: pass the name as an optional second argument (`onTool(label, name)`), store it on the `ToolStep` as an optional `name`, and add a test in `api.test.ts` for it. Keep everything else in those files as it is.

### 4.5 Sessions and System

- **Sessions** (`#/sessions`, `#/sessions/12`): keep the content (list, FPS chart, findings, feedback). Restyle as a "flight recorder": dark, monospaced times, the FPS chart as a trace on the board's PCB pattern.
- **System** content moves into the part panels (4.2). Keep `#/system` as a route that opens the board zoomed out with all labels visible, so old links still work.

### 4.6 Top bar and Settings

- Minimal top bar: logo, the capture status pill (as today), bell for alerts, **Settings**. Navigation: Board, Sessions. Parts are reached on the board itself.
- Settings stays as it is now (Assistant, Notifications, Privacy), restyled to match.

---

## 5. Look and motion

- **Palette:** near-black PCB background with a faint dark green or blue cast; copper or muted gold traces at low contrast; parts in dark greys with subtle edge highlights; one accent for the assistant (cyan or teal). Severity colors as today (`ok` green, `info` blue, `warning` amber, `critical` red), used only for problems and temperatures.
- **Light theme:** keep one, but as "clean bench" (light board, dark parts), because some users work in bright rooms. Dark is the default.
- **Type:** Inter as today for text; a monospaced font (bundled, for example JetBrains Mono via `@fontsource`) for readings, labels silk-screened on the board, and session times.
- **Drawing:** SVG, top-down or slightly isometric, flat shading. No photos, no 3D engine, no WebGL. The whole board must stay readable at 1280×720.
- **Motion budget:**
  - fans: rotation speed proportional to `percent` (0% static, 100% about 2 turns per second; never faster);
  - traces: a slow light pulse whose rate follows load;
  - liquid flow: dashed-line animation at a rate following pump RPM;
  - zoom: 300–400 ms ease;
  - everything else 150–250 ms.
- **`prefers-reduced-motion`:** no spinning or flowing; show the value as text next to the part instead (for example "1480 RPM"). Zoom becomes a fade.
- **Performance:** CSS transforms and SVG only; update animation speeds when new data arrives (every 2–5 s), not every frame from JavaScript. Pause all animation when the window is hidden (`document.visibilityState`). The app runs next to games, so it must stay under about 1% CPU when idle.

---

## 6. States to design

| State | What the board shows |
|---|---|
| Loading (no overview yet) | The board outline drawing itself in, with "Looking over your PC…" |
| Healthy | Dark, calm, slow fans, no markers, verdict "Your PC looks healthy" |
| Warning / Critical | Markers on parts, verdict counts them, the part outlines pulse |
| Missing data (no PawnIO, no sensors) | Parts still drawn, grey, with "No temperature reading: needs the PawnIO driver" on the part |
| GPU doesn't report fans (`gpus` empty) | The card drawn without fan animation and "This graphics card doesn't report its fans" |
| Laptop (`coolingType: "Unknown"`, soldered RAM) | A simplified board: no case fans, RAM drawn as soldered chips, battery on the Windows chip |
| Service not reachable | The board dark and powered off, with the red status pill and "AIAnalyze service is not running" |
| Assistant not set up | The assistant chip greyed, clicking it shows the existing setup message |
| Playing | Game mode (4.3) |

---

## 7. Accessibility

- Every part is a focusable element (`role="button"`, `aria-label` such as "Graphics card, NVIDIA GeForce RTX 5080, 64 °C, 1 warning"). Arrow keys move between parts, Enter zooms in, Escape zooms out.
- The text strip of items under the board (4.1) is the source of truth for screen readers; markers are `aria-hidden` duplicates.
- Never use color alone: markers carry an icon and severity text.
- WCAG AA contrast on the dark board, including silk-screen labels.

---

## 8. What not to do

- No fake activity: no idle "scanning" animations, no random blinking LEDs, no RGB rainbow effects.
- No invented readings or default values (a missing temperature is not 0).
- No new API calls, fields or endpoints; no changes to the logic files listed in section 1.
- No 3D or game engines, no images downloaded at runtime.
- Don't hide information: everything visible today (checks, evidence, cooling, RAM slots, sessions, settings) must still be reachable.

---

## 9. After Lovable

The branch `design-inside-a-pc` comes back to the main repository the same way as before: the second computer builds it (`npx tsc --noEmit`, `npx vitest run`, `npm run build:local`), checks it with `?mock=1` and against the real service, and only then does it go to AIAnalyze-UI `main` and the `ui` submodule pointer.

---

## 10. Answers to Lovable's first questions

- **Drive type (M.2 or bay):** not available. Windows reports SSD or HDD per physical disk, but not the connector, and not which drive letter is on which disk. Draw all drives the same way.
- **Laptop or desktop:** a laptop has a Health check with id `battery` in `/api/health` → `report.checks` (it exists only on PCs with a battery). Use that first. Fall back to "cooling `Unknown` and no system fans" only when the health report isn't loaded yet.
- **Fan with RPM but no percentage:** RPM is a real reading, so the fan spins. Base the speed on RPM: 3000 RPM or more is the top speed (2 turns per second), 0 RPM stands still. Show the RPM as text. A fan with neither value stays still.
- **Check now:** it exists. `usePc` in `use-pc.ts` returns `checking` and `checkNow`, which call `api.check()` (`POST /api/health/run`). The Health screen uses them in `health.tsx`. Put the same button in the Windows panel. `use-pc.ts` polls `/api/health` every 2 s after **Check now** only while `view === "health"`. If the Windows panel is a different view, add it to that condition. That is an allowed change to `use-pc.ts`; list it in your report.
