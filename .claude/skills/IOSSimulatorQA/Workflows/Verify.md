# Simulator Verification

Build, launch, inspect, and record evidence. This workflow is for preflight, not a substitute for device testing.

## Step 0 — Sufficiency Check

1. Read the changed area and the repo's build path.
2. If the environment lacks Xcode, a matching runtime, or a build manifest, stop and report the blocker with the missing prerequisite.
3. State which platform path you are using: xtool/Linux or Xcode/Mac Simulator.

## Steps

1. Check prerequisites and never print secrets:
   - macOS with Xcode and an installed iOS Simulator runtime for Simulator work.
   - `xcodegen` for XcodeGen projects.
   - `ios-deploy`/`idb` only if already installed; do not install silently without need.
2. Prepare gitignored config files from their examples when the repo requires them. Do not commit them.
3. Run the core/unit tests first. Capture the exact command and result.
4. Build the app unsigned:
   ```bash
   export PATH="/usr/bin:/bin:/usr/sbin:/sbin:/opt/homebrew/bin"
   ```
   Use the repo's commands from the Ground Truth section above. Do not invent a scheme name.
5. If building for Simulator, boot one concrete device, install the `.app`, and launch by bundle id. Capture the launch exit status.
6. Verify the changed flow:
   - Screenshot the initial and changed screens.
   - Check light and dark mode where supported.
   - Check Dynamic Type at a large setting.
   - Use Accessibility Inspector or `idb` to confirm labels and 44pt targets.
   - Capture console logs with timestamps for failures.
7. Record PASS, FAIL, or BLOCKED for each check. List device-only or hardware-only checks explicitly. Never turn a skipped device check into a pass.

## Repo Notes

- There is no current build manifest. Treat build, simulator, and TestFlight verification as blocked until a project file is added.
- Once a manifest exists, record the exact xcodegen or SwiftPM command here and in CI.
- Current safe check is repository hygiene only: `git diff --check` and secret scan; do not call that a build.

Harbor is not buildable from the current tree: no project manifest exists. Do not report build, test, or deploy success until that is fixed.
