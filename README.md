# LatheBerth

[配布ZIPをダウンロード](./LatheBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Nested angular-grid planner for a small family of full-turn Blender Screw profiles.** Choose finite step counts that divide each original master, keep prescribed angular landmark vertices, and stay within an analytic radial chord error bound, with a common recommended step count and limited exceptions. Minimize total triangulated face count; optionally impose a total triangle budget. New editable proof scenes use the real Screw modifier.

## Run
Python 3.10+ (standard library):
```sh
python3 lathe_berth.py examples/atelier-kit.json plan.json
blender -b --disable-autoexec --python-exit-code 8 --python blender_export.py -- examples/atelier-kit.json plan.json my-proof
```
The second command uses Blender (4.3.2 tested) to evaluate real master and selected step meshes, verify topology, measured angular error and master-grid subset, and save a new editable lathe-proof.blend plus native-proof.json in a new directory. Refuses stale/altered reports, HOLD, existing output directories; does not alter an input .blend. All meshes contain original edge profiles and un-applied Screw. Both viewport and render steps set to chosen value; native audit evaluates viewport depsgraph, not an actual render-mode run. Review before applying/sending to a real production pipeline. Open included examples/native/atelier-kit-before.blend and after.blend for comparison.

## Inputs
One tick = 1/1024 Blender unit. Profile is 2–40 (radius,height) integer vertices, strictly increasing height ±32768, radius 0–32768, zero radius endpoints only. At least one nonzero radius. Full turn 2π about local Z, no helical height, one iteration, binary axis merge threshold 0.25 tick; no other modifiers, arbitrary curve or profile faces, non-axis origin, negative radius, nonuniform transform, UV/normals/material preservation. Only 1–20 profiles and 1–48 sorted distinct steps candidates 3–360. Each master has 3–360 steps; selected n must divide master steps. A landmark [a,b] is the fraction a/b of a full turn (0≤a<b≤360), reduced duplicates rejected. It must appear among chosen n vertices (a*n divisible by b). locked requires selecting original master. max_error_ticks is an integer upper bound; 0.125 tick is reserved as a conservative numerical margin. triangle_budget is null or integer >0. exception_cap limits profiles with n unequal to chosen common count. The common count is a planning value, not a live Blender driver.

Objective: minimum total triangles, then exceptions, changed profiles from master, common count, lex per-profile step counts. READY exact within finite model and specified safety margin only. HOLD may report minimum attainable candidate if the triangle budget is too small; output is blocked. Chord error concerns the radial cross section of ideal circular rings at source profile heights, not a general mesh Hausdorff error. Master vertex subset does not imply shared tessellation, seamless LOD transitions or no cracks when adjacent meshes are mixed. No physical manufacture guarantee.

## Examples
- atelier-kit: 2640→538 triangles, common 24, exceptions Spire 15 / Halo 40. 79.6% fewer calculated triangle primitives. No measured runtime/speed claim.
- shared-only: no exceptions, all 120, 2640 triangles.
- locked-spire: immutable 120-step profile, 1 exception, 1872 triangles.
- budget-hold: hard budget 250, feasible min 538. incompatible-mark: impossible master denominator. guard-boundary: nominal sagitta about34.926 <35 but reserved margin not met; HOLD.
- LatheBerth-overview.pdf, native .blend/JSON and tests included.
- bash tests/verify_release.sh NEW_TEMP_DIRECTORY regenerates specs/reports, independent oracle, real Blender native proof, PDF. Requires installed Blender and ReportLab.

MIT; original synthetic geometry only. See METHODS.md and VERIFICATION.md.
