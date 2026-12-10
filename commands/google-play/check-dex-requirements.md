---
description: Check an Android / Flutter app against Google Play's DEX code optimization requirement (apps over 10 MB of DEX need 25% optimization, shrinking and obfuscation coverage) using the last release bundle and its R8 mapping
---

# Google Play: Check DEX Requirements

From 2027-02-15 Google Play requires apps with more than 10 MB of DEX code (games: more than
50 MB) to reach at least 25% coverage across optimization, shrinking and obfuscation. Apps
that miss it may lose visibility, be limited in updates or have new installs paused.

Run this in the **app project** (the Android / Flutter repo). The check is **read-only**:
never edit, create or delete a project file, and never start a build unasked.

This command covers the DEX requirement only. The memory requirement from the same
announcement needs Play Console data (Android vitals → Memory) and is not checked here.

## Step 1: Find the app

Read `applicationId` from `android/app/build.gradle(.kts)` (Flutter) or
`app/build.gradle(.kts)` (native Android). Note whether the app is a game; if unclear, treat
it as an app (the stricter 10 MB limit).

## Step 2: Find the release bundle and the R8 mapping

| File | Flutter | Native Android |
|---|---|---|
| Bundle | `build/app/outputs/bundle/release/*.aab` | `app/build/outputs/bundle/release/*.aab` |
| Mapping | `build/app/outputs/mapping/release/mapping.txt` | `app/build/outputs/mapping/release/mapping.txt` |

- Use the newest `.aab`. Flavors add a folder level (`bundle/<flavor>Release/`); pick the one
  that is uploaded to Play.
- No bundle: stop and ask the user to build a release bundle. Do not build it yourself.
- Bundle older than the last commit: go on, but say so in the report.
- No `mapping.txt` next to a release bundle means R8 did not run. That alone fails the
  requirement when the DEX is over the limit.

## Step 3: Measure

Save this script outside the project (a temp folder) and run it with the two paths. Pass
`-` as the second argument when there is no mapping file. `mapping.txt` can be 100 MB or
more: never open it in a reader or print it; the script streams it.

```python
"""Report DEX size of an .aab and how many classes R8 renamed (from mapping.txt)."""
import collections
import sys
import zipfile

aab_path, mapping_path = sys.argv[1], sys.argv[2]

with zipfile.ZipFile(aab_path) as bundle:
    dex_bytes = sum(i.file_size for i in bundle.infolist() if i.filename.endswith(".dex"))
print(f"DEX_BYTES={dex_bytes} DEX_MB={dex_bytes / 1_000_000:.2f} DEX_MIB={dex_bytes / 1_048_576:.2f}")

if mapping_path == "-":
    print("MAPPING=missing")
    sys.exit(0)

total = renamed = 0
kept_by_package = collections.Counter()
with open(mapping_path, encoding="utf-8", errors="replace") as mapping:
    for raw in mapping:
        line = raw.rstrip()
        # Class lines are unindented "original.Name -> obfuscated.Name:"; members are indented.
        if not line or line[0] in " #" or not line.endswith(":") or " -> " not in line:
            continue
        original, obfuscated = line[:-1].split(" -> ", 1)
        total += 1
        if original != obfuscated:
            renamed += 1
        else:
            kept_by_package[".".join(original.split(".")[:3])] += 1

percent = 100 * renamed / total if total else 0.0
print(f"CLASSES_TOTAL={total} CLASSES_RENAMED={renamed} RENAMED_PERCENT={percent:.1f}")
for package, count in kept_by_package.most_common(15):
    print(f"KEPT {count} {package}")
```

```
python <script> "<path to .aab>" "<path to mapping.txt or ->"
```

## Step 4: Judge

1. **Does the requirement apply?** DEX at or below 10 MB (50 MB for a game): it does not.
   Report that and skip the rest. Between 9.5 and 10.5 MB: say it is borderline and that
   Play Console → **App bundle explorer** shows the size Google uses.
2. **Is R8 on?** In the app module's Gradle file, look at the `release` build type:
   - Flutter turns minify and resource shrinking on for release builds by default, so a
     missing `isMinifyEnabled` / `minifyEnabled` line is fine there. An explicit `false`
     is a finding.
   - Native Android: `isMinifyEnabled = true` (`minifyEnabled true`) must be set.
   - The mapping file from step 2 is the proof either way.
3. **Is enough of the code covered?** `RENAMED_PERCENT` is the local estimate of the
   obfuscation part. At or above 25: OK. Below 25: ISSUE.
4. **What holds code back?** Search `configuration.txt` (next to `mapping.txt`; it is the
   merged rule set of the app and all its libraries) for:
   - `-dontobfuscate`, `-dontoptimize`, `-dontshrink` — each switches a whole part off;
   - whole-package keeps of the form `-keep class some.package.** { *; }`.
   Match them against the `KEPT` lines from step 3. Say for each rule whether it comes from
   the app's own `proguard-rules.pro` (can be changed) or from a library (cannot).

This is a local estimate from class names. Google computes its own coverage figure; the
official value is in Play Console → the app → **App bundle explorer** → the bundle.

## Step 5: Report

Show one table and nothing else when everything is OK:

| Check | Value | Limit | Status |
|---|---|---|---|
| DEX size | 11.79 MB | applies above 10 MB | applies |
| R8 enabled | yes (Flutter default, mapping present) | required | OK |
| Classes renamed | 88.6% (13,506 of 15,236) | at least 25% | OK |

When a check is an ISSUE, add below the table:

- the rules from step 4 that hold the most classes, largest first;
- the fix: narrow or remove the app's own broad keep rules, starting with the largest
  `KEPT` package. Keep rules for code reached by reflection, JNI or a plugin's native side
  must stay — after any change the release build needs a smoke test on a device, because a
  wrong removal only fails at runtime.

Do not change any file. If the user wants the fix, that is a separate, planned change.
