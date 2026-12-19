# ActivationPlanner — Findings Ledger

Every audit and test session, newest first, and what happened to each finding.
(KE4CON Engineering Standard — `standards/QA.md` and `standards/AUDIT-TRAIL.md`, §2.)

Status: ☑ fixed (name the regression test) · ◐ partial · ☐ open · ⏸ won't-fix (give the reason).

## Adoption audit — KE4CON Engineering Standard v1.5.0 (2026-12-19)

Reviewed 7c9d30c48d against Engineering-Standards 6dca62e482 (Full). Confirmed the Claude import, version workflow, Git attributes, ignore file and change log. The applicable standard documents matched upstream. This review covers repository setup. Product behavior remains unverified.

- ☐ Principles and audit trail. Record an independent source, relevant decision and observed result for the scenario below.
- ☐ Documentation. Verify the guide rebuild and drift check or document the equivalent process. No docs/build_all.py was found. Check recovery steps against the current guide.
- ☐ QA and workflow. Confirm all three platform jobs on this revision.
- ☐ Distribution. Verify release evidence for applicable targets, including signing where required. Record any inapplicable gates with reasons.
- ☐ .NET. Check framework and package pins, cancellation and UI dispatch against STACK-DOTNET.md for applicable code.
- ☐ P17. Reopen a field activation offline, change location and verify the original assignments survive a save and restart. Record first use, repeat use and recovery by supported platform, including elapsed time, errors, prompts and help needed.

## Audit hooks — fill in once, keep current

| Hook | This project |
|---|---|
| **Languages / stack** | C# / .NET 10, Avalonia 12.1.1, CommunityToolkit.Mvvm, QuestPDF, Ab4d.SharpEngine (3D); VOACAP + NEC2++ engines (native, optional) |
| **Build command** | `dotnet build ActivationPlanner.slnx -c Release -warnaserror` |
| **Test command** | `dotnet test ActivationPlanner.slnx -c Release` (249 tests, 2026-12-12) |
| **Coverage command** | `dotnet test --collect:"XPlat Code Coverage"` (coverlet is referenced) |
| **Static analysis / lint** | .NET analyzers in the build (warnings are errors in CI) |
| **Run / launch the app** | `dotnet run --project ActivationPlanner.UI` |
| **Input-parsing surfaces** (fuzz targets, M3) | |
| **Reference oracle** (M2) | |
| **Concurrency hot spots** (M5) | |
| **Security-sensitive surfaces** (M6) | |
| **Real-world side effects** (P8) | |
| **Canonical spec / docs to check against** (M9) | |
| **Known-latent list** | see CLAUDE.md "Unverified on hardware" |

---

## Candidates for the standard

Lessons from this project that may belong in the KE4CON Engineering Standard for every project
(ADOPTION.md, "How the standard grows"). One line each: the rule or method, the evidence, and why it is
general. Mark ☑ with the standard's version once promoted.

- ☐ <rule or method> — evidence: <session / incident> — general because: <reason>.

---

## Sessions

### 2026-12-14 — Engineering Standard 1.4.1 (PR #6)

Compared the 1.3.2 copy at `7d3865a` with the shared standard. Checked the 12 generated files against `sync_standard.py` output from Engineering-Standards commit `5cca288`. This check covers the standards files only. Application behavior was outside its scope.

### YYYY-MM-DD — <Method(s), e.g. M1 Multi-Lens + M3 Fuzz> (<who / where / which hardware>)
Scope: <what was covered — and any cap on it>.
- ☑ <finding> — fixed in PR #N. Test: <TestClass.TestName>.
- ☐ <finding> — open: <why deferred>.

---

## Sessions

### 2026-12-12 — Pass 2 step 1: CI, warnings, packages (M0 build)
Scope: build with warnings as errors, package vulnerability audit, the three test projects on Linux. Not
covered: Windows/macOS before CI, the VOACAP/NEC2++ engines (not compiled in CI; tests use the sample
models), the docs pipeline, the Help menu, screenshots, the release workflow.
- ☑ No build-and-test CI (only the release and standard-version workflows). — `.github/workflows/ci.yml`:
  Windows, macOS and Linux, warnings as errors, every test. The build already had 0 warnings; `dotnet list
  package --vulnerable` found nothing; 249 tests pass.
- ☑ Third-party licenses checked (P16): QuestPDF (Community license) and Ab4d.SharpEngine (free open-source
  license tied to this public repository) are recorded in CLAUDE.md with where each is set.

### 2026-12-12 — Registered under the standard 1.2.2 (Pass 1; tier: Full, provisional)
Registration only: `standards/`, the CLAUDE.md import, this ledger, the changelog and the version check. Not covered: everything else.
- ☐ Adoption audit (Pass 2): compare the project with each document in `standards/`, fill in the audit hooks above, record each gap here.

## 2026-12-19 | P17 review pending

Resume a saved field activation and change the operating location offline without losing the plan. Record assistance needed and results before claiming verification.
