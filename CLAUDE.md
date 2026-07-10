# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

**The Characterization Bench** — a gamified, interactive learning module on CMOS image sensors, aimed at practicing electrical engineers.

The deliverable is **one self-contained HTML file** (`The-Characterization-Bench.html`, ~149 KB). No build step, no bundler, no framework, no runtime dependencies. The only network request is Google Fonts, which degrades gracefully offline.

**Audience assumption:** a working EE. Physics stays conceptual; CMOS and commonly-deployed technologies get the depth. Don't dumb down the electronics.

## Repository layout

The final HTML is assembled by concatenating numbered part files **in order**:

| File | Contents |
|---|---|
| `part1_head.html` | `<head>`, fonts, entire CSS design system |
| `part2_body.html` | Topbar, rail, stage, toasts, modals |
| `part3_content.html` | `const MODULES = [...]` — all 10 modules of prose + quizzes |
| `part4_engine.html` | `State`, `App`, `LEVELS`, `ACHS` — gamification & rendering |
| `part5_sims_a.html` | Sim helpers (`panel`, `canvasIn`, `ctrl`, …) + sims 1–3 |
| `part6_sims_b.html` | Sims 4–6 |
| `part7_sims_c.html` | Sims 7–11, `App.init()` boot, `</body></html>` |

`characterization-bench.html` is the **generated artifact**. Never hand-edit it in isolation — edit the part file, then rebuild. Always verify the two agree.

## Build

```bash
cat part1_head.html part2_body.html part3_content.html part4_engine.html \
    part5_sims_a.html part6_sims_b.html part7_sims_c.html \
    > characterization-bench.html
```

Confirm the rebuild matches what you edited:

```bash
cat part*.html | diff - characterization-bench.html && echo "identical"
```

### Writing part files

Use **quoted heredocs** so the shell does not expand backticks or JS template literals:

```bash
cat > part5_sims_a.html << 'EOF'   # note the quotes around EOF
```

## Validation (run before declaring anything done)

Both steps have caught real bugs. Neither is optional.

**1. Syntax-check every script block with Node.**

```bash
python3 -c "
import re; h=open('characterization-bench.html').read()
for i,s in enumerate(re.findall(r'<script>(.*?)</script>', h, re.S)):
    open(f'/tmp/z{i}.js','w').write('var window={},document={},localStorage={getItem:()=>null,setItem(){},removeItem(){}},performance={now:()=>0},requestAnimationFrame=()=>{},confirm=()=>false;\n'+s)"
for f in /tmp/z*.js; do node --check "$f" || echo "FAIL $f"; done
```

⚠️ `node --check "$f" && echo OK` masks the exit code. Use `|| echo FAIL`.

**2. Drive it in a real browser (Playwright + Chromium are installed).**

Cover, at minimum:

- Every module (`App.go(i)` for i in 0..9), interacting with **every** slider, segmented control, and button.
- Listen for `pageerror` — a sim that throws during mount kills the whole `renderModule` loop.
- Real mouse clicks on rail buttons, not just `App.go()`. Overlay/z-index bugs only surface with real clicks.
- Widths **1180, 760, 430, 375**. Layout bugs live at the narrow end.
- Persistence: complete quizzes, `page.reload()`, confirm `State.xp` and `State.completed` survive.

Full-course sweep should yield **XP 2765, 10 modules, 8 achievements, level 6, 11 sims**.

## Known gotchas (all previously hit — do not reintroduce)

**Escaping in quoted heredocs.** Writing `\\'` inside a JS string lands as a literal `\\'` in the file and breaks parsing. Use `\'`. This bit 7 strings across `part3` and `part4`.

**Grid children need `min-width:0`.** The default `min-width:auto` on a grid item refuses to shrink below its content. A `white-space:nowrap` chip row blew the `1fr` track to 2559px and clipped the whole page. Root cause of the "can't click modules" bug.

**Never paper over overflow with `html,body{overflow-x:hidden}`.** It hides the symptom *and* silently breaks `position:sticky`. Fix the offending element's width instead. Verify sticky after any overflow change:

```js
// rail top should stay ~78px after window.scrollTo(0,600)
document.querySelector('.rail').getBoundingClientRect().top
```

**Media-query cascade.** Media queries add no specificity. A `@media(max-width:900px)` block placed *before* the base rule loses to it. Mobile overrides live at the **end** of the stylesheet.

**`const` arrow functions are not hoisted.** `const maxCount = () => ...` called from an init path that runs earlier throws `Cannot access before initialization` (TDZ). Use `function maxCount(){}` for anything an init path might reach.

**Sticky + transparent rail overlapped the content on narrow screens**, stealing taps and bleeding through. On ≤900px the rail becomes a static, solid-backed, horizontally-scrolling chip strip.

**localStorage is blocked in the chat preview sandbox** (and in some `file://` contexts). All storage access is wrapped in `try/catch`. `App.testStorage()` detects this and renders a download-me notice on module 0. Progress genuinely persists once downloaded or hosted — don't "fix" this.

## Architecture

### Simulations

Eleven canvas sims, registered on `window.SIMS` and listed in `window.ALL_SIMS`. They mount into `<div class="sim-mount" data-sim="NAME">` placeholders inside module prose; `App.renderModule` scans for these after injecting HTML.

Each sim follows one contract:

```js
SIMS.name = function (mount) {
  const body = panel(mount, { title, sub, tag });
  const cv   = canvasIn(body, aspect);        // hi-DPI, exposes cv.fit()
  const ro   = readoutRow(body, [...]);       // live mono readouts
  ctrl(cont, label, min, max, val, step, fmt, v => { ...; App.simTouched('name'); });

  function draw() {
    if (!cv.canvas.isConnected) return;       // ← REQUIRED: self-terminates the RAF
    requestAnimationFrame(draw);
  }
  requestAnimationFrame(draw);
  window.addEventListener('resize', () => cv.fit());
};
```

The `isConnected` guard is mandatory. Without it, every sim you navigate away from keeps running a `requestAnimationFrame` loop forever.

Call `App.simTouched(name)` on **first** interaction only — it awards XP and gates the "Bench Master" achievement.

Sims must stay **physically faithful**. Formulas the models are pinned to:

- Absorption depth: `G(x) ∝ αe^(−αx)`; blue ≲0.5 µm, green ~5 µm, red >10 µm
- Noise: `σ² = σ_read² + (S + i_dark·t) + (PRNU·S)²`
- SNR: `S/σ`, shot-limited ceiling `√S`
- Dynamic range: `20·log₁₀(FWC / σ_read)`
- Conversion gain: `CG = q / C_FD`
- iToF: `φ = arctan((Q90−Q270)/(Q0−Q180))`, `depth = cφ/(4πf_mod)`

If you change a curve, change it toward physical accuracy, not toward a prettier plot.

### State & gamification

`localStorage` key `sensorBench.v1`:

```js
{ xp, current, completed: [moduleId], achievements: [achId], sims: [simName], quiz: { [modIdx]: { answered:[qi], correct:n } } }
```

XP: 20/correct answer, 15/sim first touched, 50/achievement, plus each module's `xp` on completion. Six levels (`LEVELS`), eight achievements (`ACHS`). A module completes when every quiz question has been answered — right or wrong.

### Design system

Dark oscilloscope / lab-bench aesthetic. Deliberately not a generic template.

- `--void #0A0E13` · `--panel #111823` · `--phosphor #3DF5C4` (signal) · `--amber #FFB347` (heat/dark current) · `--violet #9D7BFF` (quantum/advanced)
- Chakra Petch (HUD labels) · IBM Plex Sans (body) · IBM Plex Mono (**all numeric readouts**)
- Every sim lives in a bezeled `.instr` panel with a phosphor grid and live mono readout
- Spectral colour (`wlToRGB`) only where wavelength is physically meaningful

Keep numbers in mono. Keep the bezel. It's the identity.

## Conventions

- Vanilla JS. No frameworks, no CDN beyond Google Fonts. Don't add a build tool.
- Ship as a single file. Anything that breaks the single-file property is a regression.
- Respect `prefers-reduced-motion` and keep `:focus-visible` outlines.
- New module → append to `MODULES` (keep `id`, `ix`, `xp`, `quiz[].a` index correct) and register any new sim in **both** `SIMS` and `ALL_SIMS`, or "Bench Master" becomes unwinnable.
