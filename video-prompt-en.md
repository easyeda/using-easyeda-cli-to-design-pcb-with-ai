# Video Prompt · Full Workflow for AI-Generated PCB Demo Videos

---

## 1. Project parameters (filled in by the user)

The right column shows the values used for this film, as an example.

| Item | Value for this film (example) |
| --- | --- |
| Product | EasyEDA Pro |
| CLI shown | `easyeda-pro`, built into client V4.1.70+; ultra-fast routing and ray-traced export require V4.1.79+; order link requires V4.1.115+ |
| Official docs | <https://prodocs.easyeda.com/> (includes the prompt "for AI coding assistants": <https://prodocs.easyeda.com/storage/texts/api/guide/cli-for-ai.md>) |
| Hero artifact (something the AI really builds with the CLI) | A PCB called "prompt badge": 32×8 LED matrix + CH32V203C8T6 + 2×HT16K33A, USB-C |
| One-line request | "Build a prompt badge, 32×8 red LED matrix..." |
| Length / frame size / frame rate | About 140 s; 1920×1080; 30 fps |
| Language versions | Chinese + English, two composites from the same project |
| Shots that must be real | Editor window, schematic, PCB, simulation, routing, ray-traced render, terminal commands and responses, DRC numbers, exported files |
| Shots allowed to be illustrative (mark "illustrative" on screen) | Installation cards, layer-explosion diagram |
| Ending action | One command generates the order link → open the PCB order page and scroll (do not submit or pay) |
| Music | Fully synthesized in code; no external audio assets |
| Fonts | Only SIL OFL fonts distributed with the project |

**Adapting to another product**: replace "schematic / PCB" with your software's main editing stages, "simulation / DRC" with your verification steps, "ray-traced board" with your finished artifact, and "ordering" with your final action (deploy, publish, etc.). The narrative structure in section 4 stays the same.

## 2. What the user needs to do

1. Install the client and confirm the CLI can connect: `easyeda-pro doctor` returns `"connected":true`.
2. One-time preparation in the UI before starting: install plugins (this film uses the official NGspice simulation plugin, imported as `.eext` via the extension manager), switch the UI language, and sign in.
3. Keep the desktop unlocked while capturing full-window screenshots and ray-traced renders.
4. Confirm licenses for third-party tools and credit them in the video.

---

## 3. Hard rules (the AI must follow)

**Real first**
- Every pixel of software footage comes from the software itself: full-window screenshots, off-screen API renders, canvas captures, ray-traced exports. The film only adds cursors, callout lines, result cards, subtitles, and counters.
- Terminal commands and responses must have actually run; long JSON may be elided with `…`. Archive all raw output.
- Time compression, parallelization, illustrative animations, and using public pages instead of login pages must be documented in the delivery notes under "what is real and what is illustrative"; mark illustrative shots on screen as "illustrative".
- Numbers in the film (part count, net count, dimensions, version numbers) must match the project or official documentation.

**Do not touch the user's things**
- Do not close or operate sessions the user opened (`origin:"user"` in `session list`), and do not terminate the user's processes. Open your own sessions when needed and close them when done.
- To show an intermediate state (e.g., "just imported, unrouted"), duplicate the project and modify the copy; do not touch the official project.
- Do not operate the user's browser, read login state, submit orders, or pay.
- On delivery, overwrite copies only; never delete a directory first (the user may have the delivered project open in the client).

**Fonts**
- Use only the OFL fonts distributed with the project, loaded under distinct family names; do not put system fonts or generic fallbacks in the font stack.
- For web captures, replace the page fonts with this OFL set and verify no system font participates in rendering.
- Before delivery, run a glyph coverage check: every character in the source must have a glyph.

**Single source of truth**
- The timeline lives in one file: visuals, ray-tracing camera positions and parameters, and music/sound-effect timings all read from it. To change pacing, edit only this file and rerun the steps that depend on it.
- All on-screen text goes through `t(Chinese, English)`; the Chinese and English cuts have identical visuals and timelines.
- Sound-effect timings derive from the visual schedule; do not hand-align them.

**Protect approved work**
- Do not silently change a version the user has approved. Back it up before editing, compare frame-by-frame or sample-by-sample after editing, and report the scope of differences (see section 7).

**Look up the API before using it**
- Use `easyeda-pro doc api --search <keyword>` and `--class-name ... --method-name ...` to look up real signatures and caveats; never write from memory.
- Check the returned `value` on every call and confirm the result before moving on.

---

## 4. Narrative structure

### 4.1 Full-film skeleton (this film: 144 s = 4320 frames)

| Time | Duration | Segment function | Shot in this film |
| --- | --- | --- | --- |
| 0:00 | 3.5 s | **Hook**: show the finished product first | Ray-traced badge, matrix scrolling `>_ easyeda-pro` |
| 0:03.5 | 6.1 s | **How to start ①** Install | Real capture of the download page → click installer → installation card (illustrative) → installed client |
| 0:09.6 | 4.8 s | **How to start ②** Hand it to the AI | The "for AI coding assistants" prompt in the official docs → paste into the terminal → AI runs `doctor`, `connected:true`, the "bridge" between terminal and editor lights up |
| 0:14.4 | 8.3 s | **How to start ③** How to use the CLI | Four cards light up in sequence: session · invoke · docs · MCP; the terminal on the left runs the corresponding commands in sync |
| 0:22.7 | 6.5 s | **One-line request** | A large terminal card types the request, then shrinks into the persistent terminal on the left |
| 0:29.2 | 12 s | **Build ①** Schematic | Eight colored Agent cursors; real sheets appear block by block following the placement log |
| 0:41.2 | 7 s | **Verify ①** Schematic simulation | Official NGspice plugin: 3V3 pull-up fails → change to 5V |
| 0:48.2 | 22 s | **Build ②** Placement + routing | Components fly from the real "just imported" frame into place → EDA ultra-fast engine auto-routes, traces "grow" in connectivity order, terminal scrolls the job log |
| 1:10.2 | 17.5 s | **Verify ②** PCB-level simulation | Layer explosion (illustrative) → DC drop, resonance, electro-thermal results |
| 1:27.7 | 4 s | **Verify ③** DRC | 8 → 1 → 0 (real check log) |
| 1:31.7 | 7 s | **Finished product** | Manufacturing files + BOM card; the ray-traced board closes layer by layer from the exploded state, components land, and it lights up |
| 1:38.7 | 6.6 s | **Finished details** | Flip over and circle the request printed in the back silkscreen |
| 1:45.3 | 5.4 s | **Product selling point** | EDA built-in ray tracer: menu and property panel (board color, pad finish) |
| 1:50.7 | 9.6 s | **Product variations** | Seven solder-mask colors sweep on the beat |
| 2:00.3 | 7.3 s | **Rebuild** | "Rebuild this board with one prompt": the terminal types out the rebuild prompt character by character |
| 2:07.6 | 11.4 s | **Final action** | Terminal runs `getPcbOrderUrl()` → link opens in the browser → public order page, circle this board's parameters, scroll to solder-mask color and shipping |
| 2:19.0 | 5 s | **Outro** | `easyeda-pro --mcp stdio`; third-party credits |

### 4.2 Recurring elements
- **Through-line**: a visual motif that runs through the film. This film uses the "cursor": the terminal cursor, eight Agent cursors, and the `>_` lit on the board.
- **Top progress bar**: Install · CLI usage · One line · Schematic · Circuit simulation · Placement · Routing · Board-level simulation · DRC · Manufacturing · Ordering; the current step is highlighted.
- **API bar**: the top of the frame shows the real API called at this step, e.g. `eda.sch_PrimitiveWire.create(…)`.
- **Subtitles**: two lines. The main line is usually ≤14 Chinese characters; the smaller line below adds the API name or a number; each stays 2–3 s.
- **Persistent left terminal**: full commands and responses scroll here.

### 4.3 Camera language (only three techniques on real footage)
1. **Push/pull**: scale full-window screenshots uniformly; the canvas follows; anchor at the window's top-left so the title bar stays in frame.
2. **Reveal**: progressively reveal real renders with a mask. Schematics reveal at the real landing points of components and wires; traces grow in the connectivity order of the routing result.
3. **Hand-back**: at the end of a stage, pull back to the full window and dissolve the film-drawn canvas into the untouched canvas in the screenshot (calibrate scale with template matching, ±1 px); the final frame is an unmodified software screenshot.

### 4.4 Rhythm
- Music at 100 BPM; at 30 fps one beat = 18 frames. Cuts, landings, color changes, and lights hit the beat or half-beat.
- Cross-dissolve 10 frames between scenes.
- When inserting a new segment, round its length to whole beats; to keep the underlying music and chords aligned, use a whole chord cycle (this film: one cycle = 4 chords × 144 frames).

---

## 5. Tech stack and visual values

| Purpose | Choice |
| --- | --- |
| Video compositing | Remotion 4 + React 18 + TypeScript; most visuals are drawn frame by frame with Canvas 2D; the same frame always produces the same image |
| 3D product shots | Ray-traced renders from EasyEDA Pro's built-in ray tracer (stage 5), composited with motion in Remotion |
| Web captures | playwright-core drives local Edge in headless mode |
| Music | Node scripts synthesize WAV sample by sample |
| ffmpeg | Use the copy bundled with Remotion |

Suggested project structure: `src/` (compositions, scenes, timeline, theme, fonts, i18n, data JSON), `pipeline/` (real data → film data, music), `tools/` (frame extraction review, glyph check, audio report, web capture), `public/` (screenshots, ray-traced images, fonts, audio tracks), `work/` (intermediate artifacts and raw output archive).

Visual values (this film, dark tech style):

| Token | Value | Use |
| --- | --- | --- |
| bg / panel / line | `#04070D` / `#0A101C` / `#1B2538` | Background, panels, dividers |
| text / dim | `#E8EEF9` / `#8391AB` | Body text, secondary text |
| brand | `#2F7BFF` | Product blue |
| ai | `#35E0C2` | AI / terminal prompts |
| amber / red / green | `#FFB224` / `#FF5B5B` / `#3DDC84` | Callout boxes, violations, pass |
| 8 Agents | `#FF6B6B #FFB020 #3EE6A8 #39C5FF #6C8CFF #B58CFF #FF7AC6 #C6F03C` | Cursor group |

Fonts (all SIL OFL 1.1): Chinese Noto Sans SC; a few punctuation marks (· ± × ≈ ≤ ≥ curly quotes) use Source Sans 3 to avoid full-width spacing in English; terminal Cascadia Code; numbers Barlow; symbols Noto Sans Symbols 2 / Noto Sans Math. Keep the license texts with the font files.

---

## 6. Execution stages

### Stage 0 · Environment check
- Check the client version and CLI connection, whether a headless session can be opened; Node and Python versions; ffmpeg; GPU; free memory and disk.
- On Windows, prefer calling the CLI from Git Bash; for complex arguments, write them into a generated code file and use `invoke --code-file`.
- **⏸ Stop and ask the user**: environment report, unclear items in section 1, things the user needs to do in the UI.

### Stage 1 · Write the storyboard
- Fit the section 4 skeleton to the product in section 1; write each segment's duration (frames), visuals, Chinese/English subtitles, source of assets, and whether it is illustrative.
- List the assets: what the CLI captures, what needs full-window screenshots, what needs web capture, what needs ray-traced renders.
- **⏸ Stop and ask the user**: storyboard, subtitle tone, length.

### Stage 2 · Really build the artifact with the CLI
The visuals, numbers, and logs in the film come from this stage.
- Use only the CLI throughout. Write each batch of operations as a script (generate an operation table → batch `invoke --code-file`); archive every command and response.
- Record timing: save the creation order and landing points of every component and wire as a log; the later block-by-block reveals and Agent cursor paths depend on it.

| Step | API |
| --- | --- |
| Part selection (LCSC part number, check SMT stock) | `eda.lib_Device.searchByProperties({supplierId})` |
| Schematic | `sch_PrimitiveComponent.create` / `getAllPinsByPrimitiveId`; `sch_PrimitiveWire.create(line, net)` (same name = connected); `createNetFlag` |
| ERC, netlist | `sch_Drc.check`; `sch_Netlist.getNetlist` |
| Schematic simulation | Official NGspice simulation plugin: `sys_IFrame.openIFrame` opens the waveform panel, `sys_MessageBus.publishPublic` passes the netlist, waveforms and measurements are viewed in the panel |
| Sync PCB, layer count | `pcb_Document.importChanges(undefined, true)`; `pcb_Layer.setTheNumberOfCopperLayers(n)` |
| Placement | `pcb_PrimitiveComponent.modify(id, {x, y, rotation, layer})` |
| Auto-routing (ultra-fast engine) | `pcb_Document.startAutoRouting({optimization: EPCB_AutoRoutingOptimization.ULTRA_FAST, engineConfig})` → poll `getAutoJobStatus(jobId)` until `completed` → `getAutoJobLog(jobId)` for the log |
| DRC | `pcb_Drc.checkDetailed()`, fix to 0 |
| Manufacturing files | `pcb_ManufactureData.getGerberFile / getBomFile / getPickAndPlaceFile / get3DFile` |
| Order link | `pcb_ManufactureData.getPcbOrderUrl()`: silently generates order data and returns a link; it does not open the browser itself |

**Ultra-fast routing notes**
- `engineConfig` contains only rules and strategies (length unit: mil); all fields are optional: `rules` (clearance, trace width, via), `layers` (direction per layer), `classes` (net classes, e.g. power trace width tiers), `pairClasses` (differential pairs, e.g. USB 90 Ω), `power.decouple` (decoupling capacitors close to pins), `pours` (board-wide copper pour, e.g. GND).
- Open and activate the target PCB before starting; geometry is committed only when the job completes normally. Cancelling mid-way discards the result, so poll until `completed`.
- The routing log scrolling in the terminal is the real output of `getAutoJobLog`. After routing, read back traces and vias and order the "growth" animation by net and connectivity order.
- **Deliverables**: an openable project, manufacturing files, all operation logs. **Acceptance**: ERC/DRC are 0; numbers can be verified.

### Stage 3 · Capture real footage

| Footage | Method |
| --- | --- |
| Full GUI window | Non-headless session + Win32 PrintWindow screenshot (works even if the window is occluded) |
| Schematic canvas | `eda.sch_Document.renderRegion(…)` off-screen render (transparent background), at three resolutions for push/pull |
| PCB canvas | `eda.dmt_EditorControl.zoomTo…` + `getCurrentRenderedAreaImage()` in tiles, then stitch; two resolutions for each stage (just imported / placed / routed / poured) |
| Intermediate states | Reproduce in a headless session on a project copy; do not touch the official project |

- Use template matching between screenshots and off-screen renders to calibrate scale and offset so the camera can "hand back" seamlessly.
- After changing the view, wait for the refresh to finish and confirm the image updated; restore the window to normal size before capturing.

### Stage 4 · Web capture
- Use headless Edge to open public pages (this film: download page, CLI docs page, logged-out PCB order page).
- Replace fonts: inject `@font-face`, point the page's original font names at the OFL font files, then inline `!important` font stacks on every element; use CDP `CSS.getPlatformFontsForNode` to verify no system fonts.
- For scrolling shots, capture one frame per position; ease in/out at both ends and move at constant speed in the middle; record the positions of elements to circle.
- Do not use pages that require login; use public pages pre-set to the artifact's parameters, and note in the corner: "not signed in · selected with this board's parameters · not submitted".

### Stage 5 · 3D product shots (EDA ray tracer)
- Open the 3D preview: `dmt_EditorControl.openPcb3DPreview()`; initialize the ray tracer: `pcb_RayTracerEngine.init()`. Ray tracing runs in a session with a UI and uses the local GPU.
- For each key state, wait for sampling to converge, then export a PNG with `pcb_RayTracerEngine.exportImage()`:
  - Solder mask and finish: `setRenderConfigurations({pcbMaterialConfig: {solder, spray}})`.
  - Quality: `renderer.rendererMaxSample`, `renderer.rendererEnableDenoise`.
  - Layer explosion state: export at each "layer spread" level from the property panel.
  - Camera: fix a few camera positions per shot, one render each.
- Composite motion in Remotion:
  - Push/pull and pan: apply to the ray-traced images.
  - Seven solder-mask colors: one ray-traced image per color, swept with a diagonal mask on the beat.
  - Layer assembly: cross-dissolve the layer-spread images from large to 0.
  - Flip: one set of camera positions for the front and one for the back.
  - LED lighting: overlay glowing points at the matrix coordinates.
- Alternatively, export directly from the client's "ray tracer": have the AI list the states and camera positions to export, then export them one by one.

### Stage 6 · Package data and schedule
- Convert real data into film JSON: board geometry and traces, schematic reveal regions, asset list, BOM (taken verbatim from the exported xlsx), simulation results, ERC/DRC records.
- Agent schedule: split the operation log by region or functional block across eight Agents; compute each cursor's position and action per frame.
- After changing the schedule, rerun packaging, then rerun the music.

### Stage 7 · Remotion compositing
- One component per scene, depending only on the current frame number and data; use a fixed seed for randomness.
- Wait for images and fonts to load with `delayRender` / `continueRender`.
- The terminal component types per frame; responses appear line by line.
- Insert new segments with a remap from "global frame → main timeline frame / inserted segment frame" so the main timeline stays unchanged.
- Register two compositions for Chinese and English; set the language before rendering.
- **⏸ Stop and ask the user**: after the first two or three segments, render a contact sheet of key frames and confirm the style before continuing.

### Stage 8 · Music and sound effects (synthesized in code)
Use a Node script to synthesize a 44.1 kHz, 16-bit stereo WAV sample by sample, and place it in Remotion's `<Audio>`. No audio assets are used, so there are no licensing issues.

**Music**
- 100 BPM. Chord loop Em9 → Cmaj7 → G6 → Dadd9, 8 beats per chord; the ending resolves to E major.
- Parts: pad (low-pass around 2.6 kHz) + eighth-note arpeggio + kick (pitched-down sine, with 10 ms clicks at harmonics 3, 5, and 9 so the beat is audible on phone speakers).
- Duck the whole mix during simulation segments; add an impact and a resolving chord at the end.

**Sound effects (derived from the visual schedule)**

| Visual event | Timbre |
| --- | --- |
| Terminal typing | Short key clicks, at most one per frame |
| Component placement, card landing | Plucked string, pitch from the E major pentatonic scale |
| Wire connection, net label, trace growth | Very light tick, rate-limited |
| DRC violation | Two short beeps and one long beep |
| Check passes, stage complete | Four-note arpeggio chime |
| Camera push/pull, window switch | Noise sweep |
| Opening, product lights up | Impact: pitched-down thump + noise decay |
| Color change | Swish with stereo pan following the sweep direction + a bell from the current chord |

**Mixing and mastering**
- Reverb: Schroeder structure (6 comb filters + 3 all-pass filters, different left/right delays).
- Master chain: reverb send 200 Hz high-pass → 28 Hz high-pass → 3 kHz high shelf (about +4 dB at the top) → normalize → tanh soft limiter.
- Targets: integrated loudness about −15 LUFS, true peak ≤ −1 dBTP, loudness range ≤ about 7 LU, 2–6 kHz energy share ≥ 1%, sound-effect density ≤ about 22/s.

**Engineering requirements**
- Limit same-type sound effects to N per frame to avoid +6 dB stacking from repeated triggers in one frame.
- Use a fixed seed for random numbers; reset the seed at segment boundaries so adding effects later does not affect earlier ones. To reduce an effect, set its gain to 0; do not delete the call.
- **⏸ Stop and ask the user**: listen to the first mix on headphones and phone speakers.

### Stage 9 · Render and QA
- Render the Chinese and English versions; extract frames from the start, middle, and end of each segment into contact sheets and review them.
- Check: text does not overflow or overlap; numbers match the project; zero missing glyphs; illustrative shots are marked; third-party footage is credited.
- Audio: produce per-segment loudness, band-share, event-density reports and a spectrogram; verify audio/visual alignment with cross-correlation.
- Optional: ask another model to review the music. If it cannot hear audio, give it the music script, objective reports, and the spectrogram. Record the reasons for both accepted and rejected feedback.
- If uploading to a web platform, also produce a version under 100 MB (x264 two-pass at about 4.3 Mbps, audio stream copied).

### Stage 10 · Delivery
- Chinese and English final cuts.
- Delivery notes: film structure table, environment and versions, reproduction steps, key APIs, "what is real and what is illustrative".
- Rebuild prompt: generated from the same data file as the text typed in the film.
- Artifact project and manufacturing files; distribute fonts with the project and include the OFL license.

---

## 7. Rules for revisions and iteration

1. **Insert a new segment**: keep the main timeline unchanged; insert with a frame remap; round the length to whole beats so the beat grid runs through the seam.
2. **Music follows the insert**: synthesize the new segment separately (same timbres, chords, reverb, mastering) and splice it into the original track. The script self-checks that everything outside the splice is sample-identical; apply a 0.15–0.25 s equal-power crossfade at the seam; keep the music clock running so the chords connect.
3. **Share master gain**: the main track script writes the normalization gain to JSON; the inserted segment reads it and errors if the parameters do not match, so both sides of the seam have the same level.
4. **Audio-only changes do not require re-rendering the visuals**; copy the video stream:
   ```bash
   ffmpeg -i old.mp4 -i soundtrack.wav -map 0:v:0 -map 1:a:0 -c:v copy \
     -af aresample=48000 -c:a libfdk_aac -cutoff 18000 -b:a 320k -t <duration-seconds> -movflags +faststart new.mp4
   ```
   Use the same encoding parameters as Remotion's audio settings.
5. **Ray-traced images**: a pure edit does not require re-export; re-export only if camera positions, colors, or layer states change.
6. **Back up** the previous cut, audio track, and scripts before every revision for A/B comparison.
7. **Record changes**: each round, note in the delivery notes what changed and which parts are frame-/sample-identical.

---

## 8. Pre-delivery checklist

- [ ] Every command and response in the film has archived raw output; numbers match the project.
- [ ] Only OFL fonts distributed with the project; web captures have font replacement verified; zero missing glyphs.
- [ ] Illustrative shots are marked "illustrative"; third-party software footage is credited.
- [ ] No user sessions, browsers, or accounts were operated; no orders submitted or payments made.
- [ ] Both Chinese and English versions rendered and spot-checked.
- [ ] Audio reports meet targets; listened on headphones and phone speakers.
- [ ] Differences from the last approved version compared and recorded.
- [ ] "What is real and what is illustrative" is complete; the rebuild prompt matches the on-screen text.
