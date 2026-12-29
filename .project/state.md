# now
v1.0.0 live on Pages with the ripple icon, and Pake desktop installers released for macOS/Windows/Linux; nothing in flight.

# next
Pick from the deferred pool — concurrent rings, hyperspace/warp pattern, Mono Zen markup polish, faithful preview scaling.

# settled
- Renderer is a raw WebGL2 fullscreen fragment shader — Three.js and CSS/Canvas-2D-as-primary are forbidden.
- Vanilla TS + Vite + Bun; no UI framework.
- No backend, accounts, analytics, or third-party runtime service; config lives only in localStorage.
- Initial load stays under 150 KB gzipped.
- New visual patterns plug in via `src/patterns/`; the renderer host stays pattern-agnostic.
- Stored config is validated at the localStorage boundary with per-field fallbacks; never trust the stored shape.
- Missing WebGL2 degrades to a static centered dot, never a crash.
- The renderer is the single source of session and cycle timing; audio is told when and never recomputes it.
- Garden stays decoupled from the ring; only the bell tracks it, one strike per round.
- Audio preloads unconditionally at page load — the ~6.8 MB cost for sound-off visitors is accepted.
- Failed audio samples get no retry; the session runs silent.
- Renderer and preview keep their duplicated DPR sizing; revisit only if a third GL surface appears.
- UI chrome is Mono Zen dark tokens only — no teal, no light theme, no theme switch; canvas colors stay user-configured.
- Countdown digits stay at weight 400; lighter weights read as a different typeface at 22 vmin.
- Run tests with `bun run test` (vitest); bare `bun test` uses Bun's native runner, which lacks `vi.*` and reports false failures.
- The desktop app is a Pake (Tauri) shell loading the live Pages URL — never bundle `dist/` into it or add an updater.
- Desktop installers ship on `desktop-v*` tags, versioned independently of the web app's version.
- `PAKE_VERSION` stays pinned in `desktop.yml` — bump deliberately, never `@latest`.
- The desktop window opens `--maximize`, never `--fullscreen`; `--width`/`--height` are only the restore size.
- The icon set stays trimmed — master SVG, `favicon.svg`, apple-touch-icon, `icon-512.png`; no PWA manifest, no maskable variants.
- Dependabot version-update config (`.github/dependabot.yml`) was removed on purpose; security alerts stay enabled separately — don't re-add the file without asking.
- TV casting is OS/browser mirroring per `.project/CAST-TO-TV.md` — don't re-research it, and never add the Cast SDK or a custom Web Receiver.
- Dependency fixes are committed directly on `main`, no branch or PR; Dependabot security PRs are never merged — let the bot PR auto-close.

# hazards
- `public/audio/bell.wav`: owner's first-party WAV authored as a seamless loop — any re-encode or resample pads the seam and breaks the chain.
- `src/audio/controller.ts`: switching beds with a gain ramp leaks the outgoing bed's tail once master rises; the switch must hard-zero the old bus.
- `src/audio/scene.ts`: Tone's `restart()` silently no-ops on a stopped one-shot — the bell retriggers via `player.start()`.
- `src/shaders/expanding-ring.frag`: ring count is hardcoded, not parameterized — concurrent rings is a shader change, not a config change.
- `public/icon-512.png`: must stay RGBA (color-type 6) — rasterizers emit color-type 2 for the opaque plate, and Tauri's Linux icon path then panics at `generate_context!`.
- `.project/EXPLORE.md`: predates the shipped audio and still says no Web Audio code exists — verify against code before trusting.
