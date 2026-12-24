# Native PartDesign Multi-Rail Sweep: Stage 1 Technical Design

| | |
|---|---|
| **Project** | Native PartDesign Multi-Rail Sweep (FreeCAD FPA Grant) |
| **Author** | Kelvin Nyabuto (`KeynetikSystems`) |
| **Stage** | 1, Coordination, Design and Feasibility |
| **Version / date** | v8, 2026-12-24 |
| **Status** | Work in progress: draft for maintainer review, subject to change |
| **Grant issue** | <https://github.com/FreeCAD/FPA-grant-proposals/issues/130#issuecomment-7948939002> |

> **Work in progress.** This design will change with maintainer feedback and
> prototype results. Class names, property names and backend choice are
> proposals until recorded as decisions (Section 2). Comments are welcome on the
> grant issue.



**Maintainers:** Sections 1–4 cover the decisions. Section 5 onwards is implementation detail.

---

## 1. Summary

This project adds a native, parametric multi-rail sweep to PartDesign. It takes closed profiles and at least 2 guide rails, planar or 3D, and produces a solid within 1e-3 mm of every input curve (measured by dense sampling, Section 8).

- **Integration:** extend `PartDesign::Pipe` with a new `SweepType` switch, leaving the single-rail path unchanged.
- **Engine:** a headless `MultiRailBuilder` with swappable Gordon backends, primarily `occ_gordon`, then OCCT 8's built-in classes.
- **Related work:** coordinate with the Surface workbench Gordon work and the Curves maintainer rather than duplicate them (Section 3.4).
- **Main risk:** closed profiles (Section 6.2).
- **Stage 1 deliverable:** this design, a feasibility demonstration including one closed-profile case, supported configurations (Section 3.5) and an implementation plan (Section 10.3).

### Questions for maintainers

I'd be grateful for your guidance on the questions below. So the work can keep moving, I've suggested a default for each, which I plan to follow if there are no concerns by **2027-01-07**. The one exception is question 4. If you need more time, please just let me know.

1. **Would you prefer that I extend `PartDesign::Pipe` or create a new feature (Section 4)?**
   Suggested default: extend `Pipe`, reusing its tooling and GUI. I'm happy to create a new feature if you think that's better.

2. **Would it be acceptable for FreeCAD to include a copy of `occ_gordon`, and if so, where?**
   It's Apache-2.0, while FreeCAD is mostly `LGPL-2.1-or-later` [1]. The PR #31089 branch already includes a copy in `src/3rdParty/occ_gordon`, which we could perhaps share.
   Suggested default: I won't add a copy without your approval, and `occ_gordon` remains an optional dependency found at build time.

3. **Which OCCT version would you like the first release to target?**
   Suggested default: the one used by the targeted FreeCAD release. OCCT's built-in method needs OCCT 8, while `occ_gordon` works with older versions.

4. **Would you be comfortable with the first release requiring at least 2 profiles?**
   As the proposal allowed 1, this changes the agreed scope, so I'll wait for your agreement and the FPA reviewers' (Section 3.3).

---

## 2. Decisions

After 2027-01-07, undecided items other than D4 take their defaults and are recorded as decisions. Until D6 is decided, `occ_gordon` is used only as an external build-time dependency, and this project adds none of its code to the FreeCAD tree.

| # | Decision | Status | Default |
|---|---|---|---|
| D1 | Primary Gordon backend | Prototype pending | `occ_gordon`, with OCCT built-in second |
| D2 | Target OCCT version | Needs maintainers | See question 3 |
| D3 | Feature integration | Needs maintainers | See question 1 |
| D4 | Single-profile (M = 1) behavior | To flag to FPA reviewers | Excluded (question 4) |
| D5 | Approximate results | Proposed | Rejected unless within `tol_output`; OCCT backend runs exact-only |
| D6 | Distribution of `occ_gordon` | Needs maintainers | See question 2 |

---

## 3. Scope

### 3.1 Goals

1. Accept M ≥ 2 closed profiles and N ≥ 2 guide rails, planar or 3D, forming a full grid.
2. Build a Gordon-type surface through the profile/rail network.
3. Cap and sew it into a valid solid inside the `Body` feature chain.
4. Report incompatible input with clear, actionable diagnostics.

### 3.2 Background

`PartDesign::Pipe` (`AdditivePipe` / `SubtractivePipe`) supports one spine and an optional auxiliary spine [12]. Multi-rail work currently needs external workbenches such as Curves, plus manual wrapping into a `PartDesign::Body`.

The author's private prototype skins profiles across rails but does not interpolate the rails exactly. The grant funds a new, exact implementation developed openly for FreeCAD. No prototype code is reused.

### 3.3 Deviation from the proposal

The accepted proposal says "one or more closed profiles". The first release requires at least 2, because scaling one profile along rails is ambiguous. The Stage 1 update to the FPA reviewers will state this, so it does not first appear at Stage 2 review. If they require M = 1, Appendix B gives the rule.

### 3.4 Related work

**Surface workbench Gordon tool.** A forum thread reports a tool built on `occ_gordon`, with a draft pull request (FreeCAD PR #31089) that offers a choice of algorithm and aligns closed-profile seams automatically [10]. Its branch adds `Surface::GordonSurface`; this is not in `main`. Its findings on closed profiles are covered in Section 6.2.

**Curves workbench.** It already provides Sweep2Rails and Gordon-surface tools [9]. The grant proposal commits to coordinating with its maintainer and reviewing licensing before reusing code. Stage 1 reuses none and uses Curves only as a comparison reference (Test 3).

**What is different here:** closed-profile solids inside PartDesign with a tolerance guarantee, not a surface tool or shell.

**Coordination items:**

- Share an adapter, or reuse the PR's `occ_gordon` integration, so FreeCAD has one Gordon dependency.
- Reuse the reported closed-profile case (profiles and guides in BREP form) in Test 9.
- Check the sharp-corner seam restriction (Section 6.2) against corner preservation (Section 6.3).
- Contact the Curves maintainer about Test 3, and before any later code reuse.

### 3.5 Supported configurations (first release)

| Configuration | Supported |
|---|---|
| M ≥ 2 closed profiles, N ≥ 2 rails, full grid, each rail meets each profile once | Yes |
| Planar or 3D rails and profiles | Yes |
| Profiles with C0 corners (such as rectangles), corners on rail intersections | Yes (Test 8) |
| Circle-like closed profiles with seam on the first rail, R₀ | Yes, subject to Test 9 |
| Sharp corner at the R₀ seam | No, unless the prototype shows otherwise |
| Planar end caps | Yes |
| Non-planar end caps | Yes, with different tolerance behavior (Appendix B) |
| Single profile (M = 1) | No, unless reinstated under D4 |
| Open profiles | No |
| Networks where not every rail meets every profile | No |
| Rails converging at a profile (degenerate pole) | No |

---

## 4. PartDesign Integration

This section reflects a read of `FeaturePipe.cpp` on FreeCAD's main branch [13]. The header file, `TaskPipeParameters` and `ProfileBased` are still to be reviewed before the prototype.

### What `Pipe` already has

- `Pipe` derives from `ProfileBased` and already has a `Mode` property. Its options (Standard, Fixed, Frenet, Auxiliary, Binormal) control how the section is oriented along the spine [13].
- `Sections` is an `App::PropertyLinkSubList` that already holds several sections, and `Spine` is a single link [13].
- `Pipe::execute()` builds the result with `BRepOffsetAPI_MakePipeShell`, sews it with its end caps, and builds shapes through `Part::TopoShape` element maps so faces and edges keep stable names [13].
- Renamed properties from older files are handled in `handleChangedPropertyName` and `handleChangedPropertyType` [13].

### Option A (my leaning): extend `PartDesign::Pipe`

This follows the preference raised in the grant discussion and FPA review feedback.

- Keep `Pipe` and `TaskPipeParameters` as the user-facing feature.
- **Do not reuse the name `Mode`.** It already means section orientation. Add a new enum property, working name `SweepType` (`SingleSpine`, `MultiRail`), and leave `Mode` and its Auxiliary option unchanged.
- In `MultiRail`, profiles come from the existing `Sections` property. Add a rail list `GuideRails` of type `App::PropertyLinkSubList`, to match `Sections`.
- Hide or disable properties that do not apply to the active type, such as `Spine`, `Mode` and the auxiliary spine options in `MultiRail`.
- In `Pipe::execute()`, `SingleSpine` keeps the existing `BRepOffsetAPI_MakePipeShell` path unchanged. `MultiRail` calls the engine adapter.
- The result must carry element maps (Section 8) so that recompute keeps stable topological names.
- Body integration, tip handling, placement and persistence come from `ProfileBased` / `FeatureAddSub`.
- Already released versions cannot be changed. The prototype will record how they handle documents that use `MultiRail`.

### Option B: a new `PartDesign::MultiRailSweep`

Cleaner properties, but it duplicates Body and boolean plumbing and adds a toolbar entry. This is the fallback if maintainers reject Option A. The geometry code is the same either way.

---

## 5. Architecture

### 5.1 Pipeline

```text
Sketches / edges (Sections = profiles, GuideRails)
  -> Pipe::execute()  [SweepType = MultiRail]
  -> MultiRailBuilder
       1. Validate (Section 7)
       2. Convert to canonical curves, preserve corners (Section 6)
       3. Sort into grid
       4. GordonEngine::build()  -> backend A (occ_gordon) / backend B (OCCT) / fallback C
       5. Measure deviation (Section 8)
       6. Cap, sew, validate solid, attach element maps (Section 8)
  -> Part::TopoShape (solid) + status
  -> FeatureAddSub (add or subtract in Body)
```

Only step 4 depends on the backend.

### 5.2 Backend choice

| Option | Strengths | Risks | Role |
|---|---|---|---|
| **A. `occ_gordon`** | Works on the OCCT versions FreeCAD builds against; already used in the Surface workbench work [10] | License question (D6); closed-profile problems | Primary |
| **B. OCCT `GeomFill_Gordon`** | No extra dependency; handles conversion, periodicity, intersections, sorting and reparametrization [2] | Young, changing API [8]; closed-profile problems | Second |
| **C. Custom (Appendix A)** | Full control of tolerance, diagnostics and M = 1 | Most work and risk; repeats existing libraries | Fallback only |

**`occ_gordon`** is a lightweight C++/Python library for curve-network interpolation on OCCT, based on a streamlined version of the TiGL algorithm [4][5].

**OCCT built-in.** `GeomFill_Gordon` arrived in OCCT 8 [6][7] and is independent of `occ_gordon` [10]. `GeomFill_GordonBuilder` (8.0.0) was replaced by `GeomFill_NetworkSurface` in 8.0.1 [3][8]. FreeCAD's LibPack moved to 8.0.0p1 in June 2026 [10], so the built-in classes are testable now. Later release notes say the experimental implementation was replaced by one with status reporting and an approximate fallback mode [8].

### 5.3 Adapter interface

`MultiRailBuilder` is a headless C++ module with no GUI or document dependencies, so Stage 2–3 tests run standalone. Each backend implements one interface:

```text
GordonEngine::build(profiles, rails, tolerances) -> {surface, status}
```

- **Inputs:** ordered canonical curves (Section 6), `tol_contact`, `tol_output`.
- **Output:** a `Geom_BSplineSurface` and a status object with code, message, offending profile and rail indices, snap distances and maximum deviation.
- **Approximate results:** the backend must declare them and give the deviation (D5). The OCCT backend is configured for exact results only [2].
- **Status mapping:** OCCT's ordering, intersection, periodicity and other failures [2] map into the status object, so messages (Section 7) are the same for every backend.
- **Independent checks:** validation (Section 7) and deviation measurement (Section 8) run in `MultiRailBuilder`, so the tolerance guarantee does not depend on the backend.

The feature code sees only this interface, so switching backends does not change the task dialog or document properties.

---

## 6. Input Model

Profiles P_i (i = 0…M−1) are closed wires. Rails R_j (j = 0…N−1) are edges or wires. M, N ≥ 2, and every rail meets every profile once.

### 6.1 Canonical form

Every wire becomes a single explicit, non-periodic `Geom_BSplineCurve` before reaching a backend; closed profiles have coincident end points. Conversion is exact (rational) where possible. Otherwise the error is recorded and counted in the tolerance budget.

The low-level OCCT network builder requires this form [3]. `GeomFill_Gordon` can convert curves itself [2], but one form keeps the backends consistent.

### 6.2 Closed profiles and seams

**Closed profiles are the central requirement and the highest technical risk. Test 9 decides whether the backends can handle them.**

The method itself allows them: one guide curve is used twice, as both start and end of each profile [9]. In practice it is fragile:

- Both OCCT 8 and `occ_gordon` work well on open networks, but on a closed-profile case were reported to lose seam continuity and not follow the profile boundary [10].
- The Curves Gordon tool also fails on closed profiles [9].
- OCCT developers report better curve preservation, planned for 8.0.1 [10]. Testing on 8.0.2 or later will show whether this fixes the case.

The known workaround is to rotate each profile's seam onto one guide curve. The Surface workbench draft automates this, but only for profiles that are periodic, or can be made periodic, with at least G1 continuity at the seam [10]. OCCT needs the seam guide duplicated to unwrap a closed network [2][10].

The builder therefore:

- gives all profiles the same winding direction,
- starts each profile at its intersection with R₀,
- maps seam or periodicity failures to clear diagnostics (Section 7),
- treats a sharp corner at the R₀ seam as unsupported until validated.

### 6.3 Corner preservation

Profiles with C0 joins, such as rectangles, must keep their corners as repeated knots.

- `GeomConvert_CompCurveToBSplineCurve::Add` can reduce knot multiplicity, and with `MinM = 0` can remove the knot [11]. Pass `MinM` equal to the curve degree.
- `WithRatio` controls whether the result has a uniform parameterization; check its effect on corner parameters [11].
- Record corner knot positions and multiplicities, and verify after the backend that the surface follows each corner within `tol_output`. Test 8 checks this explicitly.

### 6.4 Ordering

Users may select profiles and rails in any order. The builder sorts them into a grid or reports an error. If the D1 backend cannot sort, this becomes a user-ordering rule and Section 7 changes.

### 6.5 Tolerances and acceptance

- `tol_contact`: largest profile–rail gap accepted at an intersection, checked before the backend runs.
- `tol_output` = 1e-3 mm: largest deviation of the final surface from any input curve.
- `tol_contact` must not exceed `tol_output`. The prototype will establish how both map onto backend parameters.
- The builder never moves input geometry. If a backend snaps intersection points, it reports the distance, and a distance above `tol_contact` is rejected.
- Results, including approximate ones, are accepted only within `tol_output`.

---

## 7. Compatibility Rules and Diagnostics

| Check | Rule | Message |
|---|---|---|
| Input count | M ≥ 2 closed profiles, N ≥ 2 rails | "Multi-rail sweep requires at least 2 closed profiles and 2 guide rails." |
| Closed profiles | Closed within 1e-4 mm | "Profile i is open; multi-rail solid sweep requires closed profiles." |
| Contact | Every rail meets every profile within `tol_contact`, including rails that only graze a profile end | "Rail j does not intersect Profile i (minimum distance = X mm)." |
| Multiple hits | Each rail–profile pair meets once | "Rail j intersects Profile i at more than one location." |
| Rail convergence | No two rails meet at one point on a profile | "Rails j and k converge at Profile i; degenerate pole not supported." |
| Rail at profile seam | Expected for R₀ | Accepted, no message |
| Grid | Network sorts into a consistent grid | "Rail j crosses profiles out of order (self-intersecting or tangled network)." |
| Duplicates | No duplicate or overlapping rails | "Rails j and k coincide." |
| Winding | Consistent after normalization | Auto-corrected, with a warning |
| Seam / periodicity | Seam joins into a periodic or closed surface | "Closed profile seam could not be joined (periodicity failure)." |
| Seam continuity | Continuous within `tol_output` | "Seam of Profile i is discontinuous (gap = X mm)." |
| Snap distance | Backend snapping ≤ `tol_contact` | "Network required adjustment of X mm, exceeding contact tolerance." |
| Corner loss | C0 corners preserved | "Profile i corner at parameter X was smoothed (deviation = Y mm)." |
| Deviation | Maximum sampled deviation ≤ `tol_output` | "Resulting surface exceeds 1e-3 mm tolerance (max deviation = X mm)." |
| Approximation | Rejected unless within `tol_output` | "Result is approximate (max deviation = X mm)." |
| Solid validity | Passes `BRepCheck_Analyzer` with positive volume | "Generated solid failed topological validity check." |

Every error carries profile and rail indices so the task dialog can highlight them.

---

## 8. Solid Generation and Verification

1. Convert the Gordon surface into a `TopoDS_Face`, closing the seam if u is periodic.
2. Extract the boundary wires at v = 0 and v = 1 (the first and last profiles).
3. Cap with `BRepBuilderAPI_MakeFace` (planar) or `BRepOffsetAPI_MakeFilling` (non-planar).
4. Sew with `BRepBuilderAPI_Sewing` (tolerance 1e-3 mm), build with `BRepBuilderAPI_MakeSolid`, run `ShapeFix_Solid` if needed, and verify with `BRepCheck_Analyzer` and `BRepGProp::VolumeProperties`. The existing `Pipe` code follows a similar sew-with-end-caps pattern [13].
5. Wrap the result as a `Part::TopoShape` with element maps, as `Pipe` does with `makeElementShape` [13], so that faces and edges keep stable names across recompute. How to name the Gordon surface and cap faces is a prototype task.

**Deviation measurement.** Matching the network nodes does not prove the bound elsewhere. Sample each input curve densely (at least 200 points, or adaptively, with extra samples at corners and seams), measure the distance to the surface with `GeomAPI_ProjectPointOnSurf` or `Extrema_ExtPS`, and report the maximum.

---

## 9. Test Plan

| Test | Scenario | Pass condition |
|---|---|---|
| 1 | 3 profiles × 3 rails | Deviation ≤ 1e-3 mm, valid solid |
| 2 | 4 profiles × 5 non-planar 3D rails | Deviation ≤ 1e-3 mm, valid solid |
| 3 | 2-rail case against `MakePipeShell` / Curves `Sweep2Rails` | Hausdorff distance, sampled on both surfaces, within an agreed threshold |
| 4 | Disconnected rail, reversed rail order, open profile, converging rails, duplicate rails, mismatched winding | Handled as Section 7 specifies, no crash |
| 5 | Body attachment, additive/subtractive boolean, repeated recompute on sketch edit (stable topology and element names), save/reload, `SweepType` switching, `Pipe` / `Loft` regressions | All pass |
| 6 | Performance, for example a 10 × 10 network | Within an agreed time budget |
| 7 | Same data through each backend, including OCCT 8 | Deviation, runtime and failure modes recorded, with OCCT commit or tag |
| 8 | Rectangle profiles (4 lines) with 2 and 3 rails | Corners keep C0 multiplicity, deviation ≤ 1e-3 mm |
| 9 | Circles on 3 rails, plus the reported closed-profile case, on both backends | Valid closed solid with seam continuity ≤ `tol_output`, or a clean seam diagnostic |

---

## 10. Stage 1 Plan and Exit Criteria

### 10.1 Prototype plan

This is the working plan. Stage 1 sign-off depends only on Section 10.2.

1. **License and build check.** Ask questions 2 and 3 before writing integration code. Record the OCCT version `occ_gordon` builds against, build-system impact (such as an optional CMake `find_package`), and NOTICE and attribution requirements.
2. **Coordinate** as listed in Section 3.4.
3. **Finish the code review.** Read `FeaturePipe.h`, `TaskPipeParameters` and `ProfileBased`, and update Section 4 with anything that changes the design.
4. Run Tests 1 and 2 through `occ_gordon`.
5. Run the same data through `GeomFill_Gordon`, preferably on OCCT 8.0.2 or later, and also on 8.0.0p1 if FreeCAD still ships it. Record the exact commit or tag.
6. Run Tests 8 and 9 on both backends.
7. Run the Test 4 inputs through both backends. The Section 7 checks must cover whatever either misses.
8. **Decide D1.** `occ_gordon` becomes primary if it passes Tests 1, 2, 8 and 9 with an acceptable license and build route. If neither backend passes Test 9, evaluate seam rotation (Section 6.2) or a custom pipeline before committing to closed-profile support.

### 10.2 Exit criteria

Stage 1 is complete when these four items from the proposal are delivered:

- **Documented design:** this document, shared for review.
- **Feasibility demonstration:** working code that builds a surface through profiles and rails, including one closed-profile case, with measured deviations.
- **Supported configurations:** Section 3.5.
- **Implementation plan:** Section 10.3.

Open questions, such as licensing and integration, will be tracked on the grant issue and may continue into Stage 2.

### 10.3 Implementation plan (Stages 2–5)

| Stage | Work | Main output |
|---|---|---|
| 2 | `MultiRailBuilder`, adapter, validation, deviation check | Headless geometry module passing Tests 1–4 and 7–9 |
| 3 | Capping, sewing, solid validity, element maps | Valid solids for supported cases, clean rejection otherwise |
| 4 | PartDesign integration per D3 | Additive (and subtractive if D3 allows) feature, task dialog, recompute, save/reload |
| 5 | Tests, documentation, upstream PR | Unit tests, user documentation, examples, architecture decision records |

Timeline and compensation follow the accepted proposal. This plan changes only if D1–D6 require it.

---

## Appendix A: Gordon Reference Pipeline

This specifies the custom fallback and is the acceptance reference for library backends. With a library backend, the builder performs steps 1–2 and the backend steps 3–5.

**Gordon formula:** S(u, v) = S_u(u, v) + S_v(u, v) − S_uv(u, v)

1. **Curve conversion** as in Section 6.1 and Section 6.3. Sharp corners should lie on rail intersections, or they interpolate poorly.
2. **Seam and orientation** as in Section 6.2. Reject cases where R₀ meets a profile more than once.
3. **Intersection and snapping.**
   - Find closest points with `GeomAPI_ExtremaCurveCurve`, with a fallback for near-tangent crossings.
   - Verify distances ≤ `tol_contact`.
   - Give each profile–rail pair one shared point Q_ij. Do not use a midpoint as the final value.
   - Verify strictly increasing parameters along each curve.
4. **Common parameterization.** Reparametrize so curves in each direction share parameter values at intersections. TiGL averages the intersection parameters, which is an approximation step [9]. Unify degree and knot vectors, and expand periodic curves into non-periodic form.
5. **Surfaces and combination.** Skin the profiles (S_u) and rails (S_v), interpolate the Q_ij grid (S_uv), and combine control points as P = P^(u) + P^(v) − P^(uv), with matching weights for rational surfaces.

---

## Appendix B: Limitations and Follow-ups

- **M = 1 fallback rule**, only if FPA reviewers require it:
  - Place the profile at its rail intersection parameters and propagate it with a parallel-transport frame.
  - Scale it by the span between the first two rails (or rail centroid distance for N > 2).
  - Generate K sections (default 8) and pass them to the Gordon builder as M = K profiles.
  - Document the scale rule and K, and mark the mode experimental.
- **Sharp corners** interpolate well only on rail intersections. The existing seam alignment rejects one at the seam [10].
- **Non-planar end caps** have different tolerance behavior from planar caps.
- **Non-grid networks** are not supported.
- **OCCT API changes** [8] mean that backend is pinned to a tested version.

---

## Appendix C: Changelog

| Version | Date | Changes |
|---|---|---|
| v1 | 2026-12-21 | Initial design |
| v2 | 2026-12-21 | Added adapter, D1–D5, input model, more diagnostics and tests |
| v3 | 2026-12-22 | Summary and decisions first; added D6, corner and seam handling, Tests 8–9 |
| v4 | 2026-12-22 | Added related work, closed-profile risks, coordination and references; corrected OCCT 8 status |
| v5 | 2026-12-24 | Added question defaults, supported configurations, implementation plan and exit criteria |
| v6 | 2026-12-24 | Editorial pass to remove repetition. Aligned Section 4, Section 8 and Test 5 with `FeaturePipe.cpp`: new `SweepType` property instead of reusing `Mode`, element maps, code-review step in Section 10.1 |
| v7 | 2026-12-24 | Marked as work in progress; corrected property type, OCCT class history and `WithRatio`; noted the existing vendored `occ_gordon` in the PR branch; trimmed references |
| v8 | 2026-12-24 | Reworded questions for maintainers; 2-profile change now needs explicit agreement; narrowed Stage 1 exit criteria to the proposal's four |

---

## References

1. FreeCAD, licensing: <https://www.freecad.org/dev/academy/topics/license/>
2. OCCT, `GeomFill_Gordon`: <https://occt3d.com/dev/doc/refman/html/class_geom_fill___gordon.html>
3. OCCT, `GeomFill_NetworkSurface`: <https://occt3d.com/dev/doc/refman/html/class_geom_fill___network_surface.html>
4. `occ_gordon`: <https://github.com/rainman110/occ_gordon>
5. TiGL paper: <https://arxiv.org/abs/1810.10795>
6. OCCT 8.0.0 RC5 notes: <https://occt3d.com/dev/content/open-cascade-technology-800-release-candidate-5/>
7. OCCT PR #1131, Gordon surfaces: <https://github.com/Open-Cascade-SAS/OCCT/pull/1131>
8. OCCT releases: <https://github.com/Open-Cascade-SAS/OCCT/releases>
9. FreeCAD forum, Coons/Gordon surfaces: <https://forum.freecad.org/t/first-principles-coons-gordon-surface/72610/17>
10. FreeCAD forum, Gordon tool in Surface WB: <https://forum.freecad.org/t/integrating-gordon-surface-tool-into-surface-wb/85980/84>
11. OCCT, `GeomConvert_CompCurveToBSplineCurve`: <https://occt3d.com/dev/doc/refman/html/class_geom_convert___comp_curve_to_b_spline_curve.html>
12. FreeCAD wiki, SubtractivePipe: <https://wiki.freecad.org/PartDesign_SubtractivePipe/en>
13. FreeCAD source, `FeaturePipe.cpp` at `a98869b`: <https://github.com/FreeCAD/FreeCAD/blob/a98869b38b41610780199fcbc162e72b7d86cee2/src/Mod/PartDesign/App/FeaturePipe.cpp>