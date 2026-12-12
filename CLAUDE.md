# Activation Planner — Project Context

## Project Identity
Name: Activation Planner
Author: Jim, KE4CON
Language: C# (.NET 10)
UI Framework: Avalonia 12 (cross-platform — Windows, macOS, Linux)
Purpose: Pre-operation (and re-invokable) individual planning tool for ham radio operating sessions — POTA, SOTA, Field Day, EMCOMM, or general operating. Recommends bands, matches antennas from owned inventory, and builds packing checklists, grounded in real VOACAP propagation predictions rather than guesswork.

## KE4CON Engineering Standard (applies to this project)
This project follows the **KE4CON Engineering Standard** — the copy in `standards/` (version in
`standards/VERSION`; source: github.com/KE4CON/Engineering-Standards). It is part of these
instructions; the rules in it apply to every change here. Do not edit files in `standards/` — update the
standard upstream and re-sync with its `scripts/sync_standard.py`.

@standards/ESSENTIALS.md

The full documents are in the same folder — read the relevant one when the task calls for it (they are
deliberately NOT imported, to keep every session's context small): `standards/PRINCIPLES.md` (the why
behind each rule), `standards/QA.md` (gates and the M0–M12 audit methods — read before any audit),
`standards/AUDIT-TRAIL.md` (record formats), `standards/WORKFLOW.md`, `standards/DOCUMENTATION.md`
(read before writing any guide), `standards/DISTRIBUTION.md` (signing and releases),
`standards/STACK-DOTNET.md` (.NET projects only).

Where this project's CLAUDE.md is stricter than the standard, this file wins. Where it is looser, the
standard wins. Project-specific records live below: scope decision, layers, phases, Verified/Unverified
lists, decision records, packages.

Audit trail for this project: `docs/CHANGELOG.md` (changes) and `docs/internal/audit/FINDINGS.md`
(audits, test sessions, and their findings).

## Related Programs — Do Not Merge
- **IcomRigControl** — separate program, in-the-moment rig control/logging. Shares tech stack and architecture pattern with this project. No shared code.
- **FieldCommand IMS** — separate incident-management platform (Raspberry Pi/ICS-NIMS). No integration with this project.
- Activation Planner is scoped to **individual pre-operation planning only**. It does not do QSO logging (stays in IcomRigControl) and does not do incident/team/resource management (stays in FieldCommand IMS).

## Architecture Layers (never mix concerns across layers)
Layer 1 — **ProcessEngine**: Raw external-process I/O. Shells out to VOACAP and NEC2++ via `Process.Start`, writes input decks/geometry files, reads raw text output. No domain knowledge, no UI. All process access goes through an `IProcessTransport` interface to allow mocking in tests.

Layer 2 — **PropagationModel**: Clean C# domain classes (`BandPrediction`, `AntennaProfile`, `CircuitQuery`, `GearItem`) exposing ProcessEngine's raw output as real objects/events. Consumes ProcessEngine only.

Layer 3 — **Services**: Multiple independent peer services, each consuming PropagationModel only:
- `ChecklistService` — Template vs. Instance checklist logic
- `MissionTypeService` — mission type selection (POTA/SOTA/Field Day/EMCOMM/general); drives gear suggestions and propagation framing (EMCOMM → NVIS/regional CIRCUIT setup — changes the *question* asked of VOACAP, never the physics-based answer)
- `GearInventoryService` — owned gear, antenna category-mapping, Option A/B trigger logic
- `PotaService` — split internally into (a) read-only spot/park data client, and (b) self-spotting. **Neither requires authentication** — POTA's spot endpoints (read and post) are plain unauthenticated HTTP calls; only *log upload for award credit* (a separate, out-of-scope operation) uses Cognito auth. Confirmed endpoints:
  ```
  GET  https://api.pota.app/spot/activator
  GET  https://api.pota.app/spot/comments/{act}/{park}
  GET  https://api.pota.app/stats/user/{call}
  GET  https://api.pota.app/park/{park}
  GET  https://api.pota.app/location/parks/{loc}
  GET  https://api.pota.app/programs/locations/
  POST https://api.pota.app/spot/   (self-spot = spotter == activator)
  ```

Layer 4 — **UI**: Avalonia views and viewmodels. Consumes Services and PropagationModel only.

## Coding Standards
- C# 12 features, .NET 10 target
- Nullable reference types enabled
- async/await for all I/O (process shell-outs, POTA HTTP calls) — no blocking calls on the UI thread
- CancellationToken passed through all async paths
- Records for immutable data (`BandPrediction`, `AntennaProfile`, `CircuitQuery`, `GearItem`, `MissionTemplate`)
- No magic numbers — VOACAP card format constants and NEC2++ geometry constants centralized in dedicated constants files
- MVVM: **CommunityToolkit.Mvvm** (`ObservableObject`, `[ObservableProperty]`, `[RelayCommand]`) — not ReactiveUI
- Unit tests required for: VOACAP input deck formatting (fixed-column, bug-prone), VOACAP output parsing, Option A/B antenna trigger logic (height/length-to-wavelength math), the dipole empirical comparison harness, POTA auth flow
- **Debugging / hardening sessions: read and follow `docs/BUG_HUNTING_PLAYBOOK.md`.** It defines the pillar model, a method pipeline ordered by bug-yield (static analysis → VOACAP/NEC2++ oracle diff + fuzz → correctness-critical/failure-path → human), a per-session workflow, and the one rule — **every bug found gets a regression test before moving on.** Getting the propagation math right is only one pillar; most bugs live in the services, UI, integrations, and persistence.

## Solution Structure
Separate `.csproj` per layer, compiler-enforced boundaries via `ProjectReference`:
- `ActivationPlanner.ProcessEngine` (+ `.Tests`)
- `ActivationPlanner.PropagationModel` (+ `.Tests`)
- `ActivationPlanner.Services` (+ `.Tests`)
- `ActivationPlanner.UI`

## Approved NuGet Packages (list before adding — see "What NOT to Do")
- **Avalonia** 12.x (UI) — `Avalonia`, `Avalonia.Desktop`, `Avalonia.Themes.Fluent`, `Avalonia.Fonts.Inter`; `Avalonia.Diagnostics` (Debug only)
- **CommunityToolkit.Mvvm** 8.x (UI MVVM — `ObservableObject`/`[ObservableProperty]`/`[RelayCommand]`)
- **xUnit** + `xunit.runner.visualstudio` + `Microsoft.NET.Test.Sdk` (test projects only)
- **QuestPDF** 2026.x (Services — PDF plan export). Community license (free for small orgs/individuals), set once at startup via `QuestPDF.Settings.License = LicenseType.Community`.
- **System.IO.Ports** 10.x (Services — external NMEA GPS receiver over USB/serial, Item #18; cross-platform incl. Linux/Raspberry Pi).
- Persistence uses framework `System.Text.Json`; network I/O (POTA, geo-IP) uses framework `System.Net.Http.HttpClient` — no packages needed.
- **Ab4d.SharpEngine** 4.1.x + **Ab4d.SharpEngine.AvaloniaUI** 4.1.x (UI — the 3D far-field surface view, Item #17). Vulkan-based; the app falls back to the 2D polar plot when no Vulkan GPU is present. **Free open-source license** (tied to the public repo + the `ActivationPlanner.UI` assembly), set once at startup via `Ab4d.SharpEngine.Licensing.SetLicense(...)` in `App.axaml.cs`. (ab4d added Avalonia-12 support 2026; the old "Avalonia-11-only" blocker is resolved.)

## Feature Priorities (build in this order)
Phase 1: Gear inventory — guided/required first-use setup wizard (step-by-step, Back/Next, progress indicator, skippable categories, Finish summary). Antenna entry uses a sub-list-and-detail pattern (add one antenna at a time to a running list, not a flat form). Data persists and is fully editable afterward via a separate non-wizard screen.
Phase 2: VOACAP shell-out (ProcessEngine + PropagationModel) — input deck writer, `Process.Start` invocation, output parser
Phase 3: Antenna category-mapping + Option A/B trigger logic (community library vs. NEC2++ custom modeling)
Phase 4: Avalonia UI — core planning screen (band/antenna recommendations, combined list + chart/graphical view)
Phase 5: Checklist/Template engine + Mission Type selection
Phase 6: GPS/location integration (refresh-on-demand, not continuous tracking)
Phase 7: POTA integration — read-only spots/park data and self-spotting (both are plain unauthenticated HTTP calls; no login flow needed). **Self-spotting is now ENABLED (2026-08-14).** POTA's helpdesk (Shep, WY8N) confirmed the spot API is undocumented-but-widely-used and tolerated for third parties, with the caveat that it can change without notice. Our use is deliberately good-citizen: manual only (one press = one spot), self-spot only (spotter == activator), identified via `source="Activation Planner"` + descriptive User-Agent. Controlled by the `selfSpottingEnabled` flag in `App.axaml.cs`.
Phase 8: NEC2++ shell-out (Option B custom antenna modeling)

## Key Domain Rules

**Antenna Option A/B trigger logic:**
- Verticals: if actual height falls within 0.25λ–1.25λ at the band being evaluated (documented distortion zone), trigger Option B regardless of library match.
- Dipoles: if actual height differs from the library file's assumed height by more than ~0.05λ at that band, trigger Option B. **This threshold is provisional** — validate empirically against real VOACAP output once the shell-out exists, and tune before treating it as final.
- Length gets the same wavelength-relative treatment as height (an EFHW's electrical length varies by design band even though the category name is the same).
- Ground conductivity is auto-looked-up from FCC data by location (not operator-entered), mapped to the nearest standard VOACAP ground preset (good/average/poor).
- Radial count/length for verticals: operator-entered.
- Feed point type (center-fed, end-fed/EFHW, end-fed random wire, off-center-fed, base-fed) is a required gear field — needed for accurate modeling and to distinguish antennas that share a category name.

**Gear/checklist suggestion logic:** always owned-inventory-first, unowned-items-secondary. Never mix "you own this" and "you should acquire this" into one undifferentiated list.

**Replanning:** stateless — no session/activation history tracked. Each replan uses current time + current solar data. Manual per-query band-exclude toggle available as a non-persisted filter.

**Location:** refresh-on-demand GPS only. No continuous/background tracking.

## What NOT to Do
- Do not implement features out of phase order without explicit instruction
- Do not add NuGet packages without listing them here first
- Do not put VOACAP/NEC2++ shell-out logic in ViewModels or Services
- Do not put UI code in ProcessEngine or PropagationModel
- Do not use `Thread.Sleep` — use `Task.Delay` with `CancellationToken`
- Do not swallow exceptions silently
- Shell out to VOACAP and NEC2++ via `Process.Start` — never link or embed them in-process (this is what keeps GPLv2 NEC2++ from reaching the planner's own AGPLv3/GPLv3 code). Do not modify either tool's source. Redistribution/bundling **is** allowed (Item #19) — follow the obligations in "Third-Party Tool Licensing & Redistribution" below **to the letter**.
- Self-spotting was gated pending POTA contact; **POTA was contacted and replied (2026-08-14) that third-party API use is tolerated (undocumented, may change without notice), so it is now ENABLED** with good-citizen constraints (manual-only, self-spot only, identified via source/User-Agent). Keep those constraints — do not add background/automated/bulk spotting or spot anyone but the operator.

## Third-Party Tool Licensing & Redistribution (Item #19 — follow to the letter)
The installer bundles VOACAP and NEC2++. Obligations below were verified against the actual license files; full detail and quoted texts live in `docs/THIRD_PARTY_LICENSES.md`. **Not legal advice — a license review before public/commercial distribution is recommended.**
- **VOACAP** (voacapl core): US-Government work, not subject to U.S. copyright ("NTIA/ITS has no objection to the use of this software for any purpose"); J.A. Watson's port modifications are CC0. Redistribution and commercial use are permitted. **Obligation: include the NTIA/ITS disclaimer text.** Do **not** bundle voacapl's two GPLv3 utility files (`dst2csv.f90`, `dst2ascii.f90`) — unused data-conversion tools; excluding them avoids GPLv3 entirely.
- **NEC2++** (necpp): **GPLv2.** Redistribution is permitted as a **separate, shelled-out program** (aggregation — does not affect the planner's own license because it is never linked in-process). **Obligations:** (1) include the **GPLv2 license text**; (2) provide the **corresponding source or a written offer** (necpp is public on GitHub — ship a source copy or a clear offer + link); (3) attribution.
- **These notices must appear in ALL of:** the project **README**, **every piece of project documentation we produce**, and **a license-notices screen shown during installation** (plus a notices folder in the install).
- **Ship-time checklist (do not skip):** ☐ NTIA disclaimer bundled & shown ☐ voacapl GPLv3 utility files excluded ☐ NEC2++ GPLv2 text bundled & shown ☐ NEC2++ corresponding-source offer bundled ☐ notices displayed by the installer ☐ notices in README + all docs.

## Version Scope
**v1.0** covers everything in this document. **Future / not in scope now:**
- **Multi-park/route planning (v2.0)** — sequencing band/antenna plans across multiple stops in one day, with inter-stop timing. Deliberately deferred until v1.0's single-session planning model is built and proven; it requires a different planning unit (a route, not a single session) rather than an extension of the current data model.
- _(3D far-field antenna surface view — no longer deferred. ab4d shipped Avalonia-12 support for `Ab4d.SharpEngine.AvaloniaUI`, so 3D was validated and built into v1.0 alongside the 2D plots; see "Added Mid-Build".)_

## Additional v1.0 Features (beyond core planning)
- **Export plan as PDF** — operator-selectable content (bands/antenna/checklist, any combination), triggered via a dedicated Export button
- **Propagation trend view** — rolling few-hour window, automatic background VOACAP sampling every ~15–30 min, session-local only (no persistence, consistent with the stateless-replanning rule)
- **Grey-line indicator** — real sunrise/sunset from lat/lon+date; highlights when a band VOACAP already ranks well coincides with the grey-line window — never a separate ranking boost, to avoid double-counting an effect VOACAP's own model likely already reflects. **Presented as its own dedicated tab** (revised — the subtle chart overlay proved too hard to see; see the "Added Mid-Build" note and Decisions Log Item #13 revision), **not** an overlay on the heatmap.
- **Quick Mode** — fast-access entry point reusing the same replanning logic (Item #4), skips setup screens and lands directly on the full (not truncated) band/antenna recommendation view


## Additional v1 Features — Added Mid-Build
- **Local + UTC time/date display** — persistent header/status bar, local above UTC, both live
- **Antenna far-field pattern plots (2D AND 3D — v1.0)** — one **Antenna Patterns** tab with a **2D/3D toggle**. The **2D** view is an EZNEC-style elevation polar plot (Skia): labeled dB rings (0/−10/−20/−30), elevation angle labels both sides, a red lobe, and a distinct green **take-off angle** line. The **3D** view is a rotatable far-field surface via **Ab4d.SharpEngine** (Vulkan): gain = distance-from-center + blue→red color, surface wireframe, a ground plane (range rings + N/E/S/W compass), zenith/horizon labels, and the take-off line; auto-fits the camera; falls back to 2D if no Vulkan GPU. Both driven by a full azimuth×elevation gain grid from NEC2++ (or a representative model in sample mode). The chapter opens with a plain-language antenna-theory primer. **3D was previously deferred (engine was Avalonia-11-only); ab4d added Avalonia-12 support, so it's now shipped.**
- **GPS priority:** external hardware GPS receiver (USB/serial NMEA) takes priority when connected, on either desktop or laptop machines; falls back to geo-IP otherwise. Not OS-level Wi-Fi-based location services.
- **Installer bundles VOACAP and NEC2++ directly** — both are redistributable per their respective terms (see Item #3 in Decisions Log for VOACAP; NEC2++ is GPLv2). Include a license notices screen/folder satisfying both.
- **Grey-line indicator is its own dedicated tab**, not a subtle chart overlay — same underlying correlation-highlight logic from Item #13, given clearer visual presentation.
- **Visual design direction:** flat surfaces with intentional depth — soft drop shadows, panel elevation/layering, a strong accent color, real hover/press micro-animations. Avoid literal skeuomorphic 3D/bevelled buttons (dated style).


## Reference
Full planning history and reasoning: `Activation_Planner_Decisions_Log.md` / `.pdf`, `Activation_Planner_Kickoff_Memo.pdf`, `Activation_Planner_Reference.pdf`.

---

## Documentation & Installer Standards

These apply to **every** user-facing document (installation guide, user manual, programming guide, README) and **every** installer / setup script in this repo. Locked house standards.

### Audience & voice
- Assume a **lazy, non-technical reader**: does the least effort, won't read ahead, copy-pastes literally.
- **Plain, simple, layman's language**; short sentences. Detailed but easy to follow.
- **Spell out every step and click**; name the exact button/menu/field label. Say **what the reader will see** after each action.
- **Front-load a short "In a nutshell" / "Quick version" summary** at the top of each document and each chapter, so a skimmer still succeeds.
- **Define every acronym in full on first use** — e.g. "Application Programming Interface (API)" — then use the short form.
- **Never use a placeholder a reader might type literally** (e.g. `SERVER-IP`). Tell them to substitute their real value and give a concrete example.
- **Anticipate common errors** and say exactly what to do about each.
- **Length is not a concern — thoroughness is.** Never trade completeness for brevity.
- **American English spelling** (color, center, meters).

### User manuals — depth standard (the APRS-Command User Manual is the benchmark)
- Roughly **1,500–1,800 words and ~33 content blocks per chapter**.
- **Name every UI element exactly**; **tabulate every field / column / option** with a plain-language "what it means".
- Use sub-sections for variations/edge cases; **end every feature chapter with a Troubleshooting section** (symptom → fix).
- Include dedicated **reference chapters**: Troubleshooting & FAQ, Glossary, Keyboard Shortcuts, Menu/Navigation Reference (and Licenses & Credits where relevant).
- **Ground every step in the real application UI / source** — read the actual screens; never guess a label.

### Installation guides — standard (the OpenTrack Installation Guide is the model)
- Lead with a short **"In a nutshell"** summary of the whole install (download → run → answer prompts → done).
- **Spell out every click**, name exact buttons/menus, and say **what the reader will see** after each step.
- **Automate first:** the primary path is a **one-command setup script** with **interactive prompts** (Enter accepts each default); keep by-hand steps only as a clearly-marked fallback.
- Never use a literal placeholder (e.g. `SERVER-IP`) in a step — tell the reader to use their real value with a concrete example (`http://192.168.1.50:5035`).
- Remove tricks that cause failures (e.g. "drag the folder into the window" instead of typing a path); use the real folder/file names.
- Cover **every operating system** the product supports (e.g. Windows and macOS), each spelled out.
- End with a **Troubleshooting** section (symptom → fix) and a backups / keeping-it-running note where relevant.

### Programming guides — standard (the APRS-Command / OpenTrack Programming Guide is the model)
- A developer / maintainer book that explains **how AND why** the code works — plain enough for a curious non-programmer to follow, deep enough for a maintainer.
- Every section answers **What it does → Why it was built this way → How it works**.
- **Define jargon inline** with a "Jargon, in plain words" callout; open each chapter with a "What This Is / What It Is For" and a one-sentence-version callout; close with "Why It Matters / Design Takeaways" and a **maintainer's rule** callout.
- **Ground every claim in the real source** — read the actual files and quote exact code excerpts; never invent class names, methods, or paths.
- Built on the same per-chapter-JSON pipeline (Markdown is the living source of truth). No screenshots — it is a code book.

### Installers / setup
- **Automate as much as possible**: a **one-command setup script** with **interactive prompts** whose defaults are accepted by pressing **Enter**. The fewer chances to fail installing, the better.

### House doc pipeline
- Navy + gold python-docx house style (`style.py`). **Markdown is the living source of truth**; the styled `.docx` / PDF is generated from **per-chapter JSON** (`chapters/*.json` + a `build.py`) — the same pipeline as the APRS-Command manual and the OpenTrack guides.
- Each project ships three core documents: **Installation Guide, User Manual, Programming Guide.**
