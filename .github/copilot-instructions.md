# Copilot Project Instructions: Millennium Machines RRF Configs

This repository provides structured, versioned configuration bundles for running Millennium Machines CNC (Milo v1.5) on RepRapFirmware (RRF). Its primary goal is to ship repeatable, zero‑touch SD card images for supported hardware combinations while allowing safe local customization through override layers and example templates.

Copilot should use this file to understand: directory purpose, override resolution order, naming conventions, templating placeholders, typical edit risks, and how to propose changes safely.

---
## 1. High‑Level Model

Each “machine variant” (reference builds and vendor kits) inherits a common baseline in `milo-v1.5/common/` then overrides or supplements it with variant‑specific files located in sibling directories.

Release zips are assembled so an end user can drop contents onto a freshly formatted SD card. On first boot `config.g` chains modular includes (`M98`) in a deterministic order, optionally flashing firmware and configuring WiFi AP mode.

### Key Principles
1. **Modularity**: One concern per `*.g` file (drives, speed, limits, fans, spindle, homing, etc.).
2. **Fail Fast**: Common placeholder versions of critical motion files deliberately `abort` if a variant forgets to supply a required override (`drives.g`, `speed.g`, `limits.g`, `fans.g`, `spindle.g`).
3. **Opt‑In Features**: Features like toolsetter, touch probe, software E‑Stop exist as `.example` files and are only active when the `.example` suffix is removed (and optionally edited to set pins).
4. **Idempotent First Boot**: `runonce.g` performs WiFi firmware + AP provisioning then self‑deletes via rename/delete sequence before issuing `M999` (reboot) to guarantee state.
5. **Templating**: Minimal string substitution (currently only `%%WIFI_FIRMWARE_TYPE%%`) is performed when building release artifacts.

---
## 2. Directory & File Map

```
README.md                         – Top-level usage & caution docs.
milo-v1.5/
  common/                        – Baseline config (must be extended by a variant).
    config.g                     – Master include orchestrator.
    general.g                    – Global machine mode/name & bed disable (M453, M550, M140 H-1).
    movement.g                   – Kinematics & segmentation (M669).
    drives.g (abort)             – Placeholder requiring variant override.
    speed.g  (abort)             – Placeholder requiring variant override.
    limits.g (abort)             – Placeholder requiring variant override.
    fans.g   (abort)             – Placeholder requiring variant override.
    spindle.g (abort)            – Placeholder requiring variant override.
    home{all,x,y,z}.g            – Homing macros (safety checks after motion; uses dynamic limits).
    network-default.g            – AP mode fallback (only used if no `network.g`).
    update-wifi.g                – WiFi firmware update logic (templated).
    runonce.g                    – First-boot provisioning & AP configuration.
    workzero.g                   – Empty placeholder (future work offsets macro).
    M552.1.g                     – Helper macro (invoked by runonce via M552.1 usage).
    *.g.example                  – Opt-in feature templates:
       estop.g.example           – Basic software E-Stop (trigger 0).
       toolsetter.g.example      – Tool length sensor config (M558 K1 ...).
       touchprobe.g.example      – Probe config (M558 K0 ...).
       network.g.example         – Client mode WiFi override.
       user-config.g.example     – Local calibration/backlash overrides.

  reference-fly-cdyv3/           – Reference hardware (Fly CDYv3, base BOM motors).
    README.md
    drives.g / speed.g / limits.g / fans.g / spindle.g (full implementations)
    build.env                    – BOARD + WiFi type & descriptive notes.

  reference-skr3-ez-5160/        – Reference using SKR3-EZ + external 5160 drivers.
    (Adds sense resistor config via M569.9 lines.)

  ldo-kit-fly-cdyv3/             – LDO kit variant (Fly CDYv3, LDO motors, TMC2209).

  ldo-kit-scylla-v1.0-24v/       – Scylla mainboard (integrated 2160) 24V.
    estop.g.example / touchprobe.g.example / trigger2.g.example – Enhanced “Safety Net”.

  ldo-kit-scylla-v1.0-48v/       – Extends 24V variant; only overrides `speed.g` for higher feed.
    build.env includes BASE_TYPE reference (inheritance hint for release tooling).
```

---
## 3. Load / Override Order

At runtime `config.g` executes:
1. `general.g`
2. Optional `estop.g` (if user or variant enabled; software E-Stop early)
3. `movement.g`
4. `drives.g` (MUST exist in variant; common version aborts)
5. `speed.g`
6. `limits.g`
7. `fans.g`
8. `spindle.g`
9. `network.g` OR `network-default.g`
10. Optional `toolsetter.g`
11. Optional `touchprobe.g`
12. Optional `user-config.g` (local trailing overrides)
13. Optional `mos.g` (MillenniumOS extension if installed)

Homing macros rely on properly loaded `limits.g` & `drives.g`. Order ensures safety-critical aborts happen before motion enabling features (probe/toolsetter) are loaded.

---
## 4. Variant Creation Workflow

To add a new hardware variant (e.g., new mainboard, motor spec):
1. Copy an existing variant directory as a starting point (closest electrical match).
2. Replace / edit REQUIRED motion layer files: `drives.g`, `speed.g`, `limits.g`, `fans.g`, `spindle.g`.
3. Adjust steps-per-mm, sense resistor overrides (M569.9), current (M906), standstill reduction (M917), and microstepping (M350) with rationale comments.
4. Provide `build.env` with:
   - `RRF_BOARD_TYPE` (build target string)
   - `WIFI_BOARD_TYPE` (esp32, etc.)
   - Optional `BASE_TYPE` if this variant inherits another variant's files during packaging.
   - `BOARD_NOTES` summarizing supported hardware + safety warnings.
5. Add README.md (reference format) describing: build volume, homing direction, optional devices present by default.
6. If new WiFi firmware type is required, ensure build pipeline replaces `%%WIFI_FIRMWARE_TYPE%%` inside `update-wifi.g`.
7. Test on hardware: confirm first-boot AP creation, homing passes safety checks, spindle PWM mapping, emergency stop triggers.
8. Prepare a release (see Section 10) and document differences in CHANGELOG or release notes.

---
## 5. Example & Optional Feature Activation

Files ending in `.example` are distributed to educate users. Activation involves:
1. Editing required pin placeholders (`C"<pin>"` tokens / `extin0`, etc.).
2. Renaming file to remove `.example` (e.g., `toolsetter.g.example` → `toolsetter.g`).
3. Rebooting (or `M98 P"config.g"` cautiously) to apply.

Safety Net (Scylla variant) uses additional trigger macro (`trigger2.g.example`) and redefines E‑Stop handling using `M81` + `M112` to open relay and halt. Document clearly in variant README if enabling.

---
## 6. Conventions & Style

Comment Style: Leading semicolon `;` with succinct section header. Multi-line rationale for non-obvious numbers (e.g., current, microstepping, jerk) precedes command.

Safety Checks: After homing moves, macros verify `sensors.endstops[n].triggered`. Use descriptive `abort {"..."}` messages guiding user diagnostics.

Dynamic Parameters: Use RRF object model expressions (e.g., `move.axes[0].max - move.axes[0].min + 5`) to avoid hardcoding travel distances.

Fail-Fast Placeholders: If adding a new mandatory file type, mirror pattern: common file contains `abort { "Machine-specific configuration does not contain a <name>.g file!" }` so missing variant override is obvious.

Pin Expressions: Always quote pin names (`C"PB_10"`) and note polarity (`!` prefix) or combined pins (`"PE_6+!PB_9"`) for spindle enabling/direction.

Homing Strategy: Z homes first (clearance) then XY simultaneously in `homeall.g` to minimize cycle time; individual `homex.g`, `homey.g`, `homez.g` maintain identical verification pattern.

---
## 7. Common RRF G/M Code Responsibilities (Cheat Sheet)

| File       | Primary Codes & Purpose |
|------------|-------------------------|
| general.g  | M453 (CNC mode), M550 (name), M140 H-1 (disable bed) |
| movement.g | M669 (segmentation/kinematics) |
| drives.g   | M569/M569.9 (driver dir/timings/sense), M584 (axis map), M350 (microsteps), M92 (steps/mm), M906 (current), M917 (idle %), M84 (idle timeout) |
| speed.g    | M201 (accel), M203 (max speed), M566 (jerk) |
| limits.g   | M208 (soft limits), M574 (endstops) |
| fans.g     | M950 (fan object), M106 (fan state) |
| spindle.g  | M950 R (spindle PWM pin mapping) |
| estop.*    | M950 J (input), M581 (trigger), M582 (check), triggers run macros / M112 / M81 |
| toolsetter | M558 (probe config) |
| touchprobe | M558 (probe config K0) |
| runonce.g  | M98 (include), M552.1 (custom helper), M589 (AP SSID), M471/M472 (rename/delete), M999 (reset) |
| update-wifi| M552.1 S-1 (disable), M997 S1/P (firmware flash) |

---
## 8. Object Model / Expression Usage Guidelines

Prefer object model expressions for:
* Calculating large homing travel distances (prevents damage when limits adjust).
* Accessing tool offsets safely (temporarily zeroing Z offset during homing in `homez.g`).

When introducing new macros, maintain naming: all-lowercase, hyphenless except logical multiword (e.g., `update-wifi.g`). Reserve camelCase only for variables inside expressions (`var.toolZ`).

---
## 9. Adding New Optional Hardware Macros

1. Create `something.g.example` under `common/` with a header block describing activation steps.
2. Include placeholder pins (`C"<pin>"`) and parameter quick reference inline.
3. If safety-critical, add runtime pre-flight checks (`if { condition } abort {"..."}`) to help user detect miswiring.
4. Do NOT auto-include from `config.g`; rely on user rename to avoid unintended activation.

---
## 10. Release & Packaging (Assumed Flow)

While build scripts are not present in this repo, the presence of `build.env`, placeholder abort files, and the templated `%%WIFI_FIRMWARE_TYPE%%` imply a packaging pipeline that:
1. Enumerates variant directories (excluding `common/`).
2. Merges `common/` + variant overrides (variant file supersedes same-named common file).
3. Removes any `.example` files that have a real counterpart (already handled by consumer docs) – or includes all `.example` untouched for user activation.
4. Substitutes template tokens (currently only WiFi firmware type) based on board metadata.
5. Bundles required firmware binaries (RRF + WiFi) adjacent to `/sys` for flash on first boot (referenced by README notes).
6. Generates a zip named for firmware + variant (e.g., `milo-v1.5-flycdyv3-vX.Y.Z.zip`).

If adding new template variables, ensure consistent `%%VAR_NAME%%` casing and document them here.

---
## 11. Safe Change Strategy for Copilot

When asked to modify configs:
1. Identify target variant; never edit `common/` unless change is universal (and safe across all boards).
2. For performance changes (accel, jerk, current), replicate rationale comments; never silently alter numerical constants.
3. If introducing new required file type, implement placeholder in `common/` with failing `abort` and variant implementations.
4. Run consistency diff: ensure all variants still supply mandatory overrides; if not, update them or adjust placeholder strategy.
5. For new hardware pin assignments, cross-check existing variants for naming patterns (`PA_0`, `spindlepwm`, `PB_4+PB_3`). Maintain polarity markers.
6. Preserve ordering in `config.g` to avoid safety regressions; any new optional macro should be guarded by `if { fileexists("<name>.g") }` and inserted after core motion but before `user-config.g` if it influences calibration.
7. Never remove safety `abort` messages without replacing with alternative protection.

---
## 12. Common Pitfalls & Edge Cases

* Missing Variant Overrides → Motion abort: expected; verify packaging process includes variant directory.
* AP Not Created on First Boot → Possibly `runonce.g` deleted or WiFi firmware mismatch; ensure `update-wifi.g` received correct template substitution.
* Endstop Geometry Changes → Update `limits.g` bounds AND confirm homing distances (`move.axes[n].max - min + margin`) remain sufficient.
* Spindle PWM Scaling → Ensure `M950 R0` `L` range matches physical min/max and includes colon syntax if minimum RPM is not zero (`L0:24000`). Some variants omit explicit min (interpreted as 0 at 0% duty); document if deliberate.
* Sense Resistors (5160 / 2160) → Keep `M569.9` lines grouped and commented; mismatched values risk overcurrent or misreporting.
* Idle Current Too Low → Premature torque loss during aggressive accelerations; adjust `M917` & document reason.

---
## 13. Future Enhancements (Backlog Suggestions)

* Add a formal `CHANGELOG.md` capturing variant numeric parameter changes with justification.
* Introduce automated validation script (Python or Node) to assert each variant supplies required files and no placeholder `abort` survives packaging.
* Parameter factoring: centralize shared motion constants (e.g., work envelope dimensions) in a single `dimensions.g` to reduce drift.
* Expand templating to allow conditional inclusion (e.g., auto-insert toolsetter macros when `HAS_TOOLSETTER=true` set in `build.env`).
* Add standard macros for work coordinate system management (`G54`–`G59` helpers) in `workzero.g`.
* Provide test harness docs for dry-running macros in RRF simulator (if available) or through log parsing.

---
## 14. Quick Reference – Mandatory vs Optional

Mandatory per Variant: `drives.g`, `speed.g`, `limits.g`, `fans.g`, `spindle.g`, `build.env`.

Optional Active by Presence: `toolsetter.g`, `touchprobe.g`, `estop.g`, `network.g`, `user-config.g`, `mos.g`.

Optional Templates Only: Corresponding `*.g.example` files (ignored until renamed).

---
## 15. Glossary

* **Variant**: Specific hardware combo folder under `milo-v1.5/` (excluding `common`).
* **Placeholder Abort File**: Common file whose sole purpose is to force variant override (contains `abort {"Machine-specific configuration does not contain ..."}`).
* **Safety Net**: Enhanced software-mediated latching emergency stop concept for Scylla board using relay + triggers.
* **MillenniumOS (mos.g)**: External optional macro (not in repo) that may extend UI / safety flows.

---
## 16. Example: Adding a New Board (Pseudo Workflow)

```
mkdir milo-v1.5/new-board-x/
cp milo-v1.5/reference-fly-cdyv3/{README.md,drives.g,speed.g,limits.g,fans.g,spindle.g} milo-v1.5/new-board-x/
edit drives.g  # Update M569 directions, M350, M92, currents.
edit limits.g  # Confirm endstop pin names & geometry.
edit spindle.g # Map PWM + enable pins.
edit fans.g    # Add fan objects.
edit speed.g   # Tune M201/M203/M566 per mechanics.
create build.env with proper RRF_BOARD_TYPE & WIFI_BOARD_TYPE.
update README.md summarizing hardware + differences.
```

Then ensure a release build includes this folder; verify no `abort` placeholders remain in packaged output.

---
## 17. Contact Points for Copilot Adjustments

When user asks for:             | Copilot Should
--------------------------------|-----------------------------------------------------------
“Increase acceleration”         | Edit variant `speed.g` M201, keep comments, maybe scale jerk.
“Add probe support”             | Duplicate `touchprobe.g.example` into active file, set pin.
“New board type”                | Create new variant dir (Section 16) + build.env.
“Change work envelope”          | Update all variant `limits.g` M208 lines + revalidate homing.
“Adjust spindle max RPM”        | Update `M950 R0 L<min>:<max>` & ensure speed planning docs updated.

---
End of Copilot Instructions.
