# **December Game Update · FB MM**

**Dynasty Practice**
- Added **Pass Skeleton** and **Rushing Attack** to the Dynasty **Practice Type** choices. Both use your Dynasty roster and player ratings.
- Made **Free Practice** available during supported preseason weeks, including the extra preseason weeks used by Dynasty Extensions. It remains available when you return to the hub.

**Practice Time**
- Practice time now follows the Dynasty season:
  - Before the first Sunday in November: **noon or 3:30 PM**, equally likely.
  - From that Sunday: **6 PM**.
  - From conference championship week through the rest of the season: **8 PM**.
- Main-menu practice, or a launch without a verified Dynasty calendar, uses **30% noon / 30% 3:30 PM / 30% 6 PM / 10% 8 PM**.
- Reps and restarts keep the same selected time. The loaded lighting follows that selection.

**FB MM & Compatibility**
- Restored practice support for the game build verified on December 11 and moved the plugin to FB MM's native **Game DLLs**.
- Default Practice, Drive Practice and Scrimmage remain available. The experimental expanded 7-on-7 setup is not included.

**Install**
- Close the game and both managers. Import **ExpandedPractice.dll** into FB MM's **Game DLLs**, replace the previous COT copy and enable it. Keep MMC Mod Manager closed when launching through FB MM.
- This download is for **FB MM**; the older MMC releases remain available below.

---

# **November 17 Update**

**Game Update Compatibility**
- Restored the Practice pause-menu mode switch and support for **Drive Practice** and **Scrimmage** after the November 17 game update.
- Updated the supported Dynasty Extensions controller handoff for the new game build. Default Practice is still available from the same menu.

**Install**
- Close MMC and the game, then update to **0.8.26** in Dynasty COT or replace **ExpandedPractice.dll** in your usual MMC **Plugins** folder.

---

# Aceâ€™s Expanded Practice 0.8.24

Changes since public release 0.8.21.

- Drive Practice and Scrimmage can now share the recognized Dynasty Extensions pregame controller screen. The fix applies to that specific screen. Other layouts need a separate check.
- The report tells you when practice is waiting for a session, when Default Practice is active and when a drive mode is running. Your user folder now holds reports across MMC installations.
- The included guide shows how to switch modes, finish a return, read the scoreboard and start another drive while keeping your totals. Both main-menu Practice and offline Dynasty practice are supported.

Download the standalone ZIP, close MMC and the game, and copy **ExpandedPractice.dll** into MMCâ€™s **Plugins** folder. The ZIP includes a full feature list and an illustrated player guide.

---

# Expanded Practice 0.8.21 - standalone release

Compared with the last published standalone release, **v0.8.18**.

- **A clearer name:** Drive-Based Practice is now Expanded Practice.
- **Main-menu Practice support:** use Default Practice, Drive Practice or Scrimmage in supported offline main-menu Practice as well as Dynasty Practice. Native offline/practice eligibility remains checked.
- **Updated native compatibility:** the runtime uses the current supported game layout, with exact bridge handling for current Extra Settings and the COT practice contracts. Unknown hook owners are still rejected.
- **Play-selection transitions:** the current native flow completes requested picker transitions before the next pre-snap step, including supported possession/reset situations.
- **Verified runtime and better reports:** a matching helper is SHA256-checked before launch; game-session duplicate ownership, launch/exit observation and diagnostic reports remain enabled.
- **One-DLL download:** put `ExpandedPractice.dll` in Plugins. The matching runtime helper is embedded and prepared automatically. Existing module data is retained.

Default Practice, full-drive downs/distance, Scrimmage possession changes, scores, session stats, re-spotting, side switching and the first-down line are retained features. They are not all new in 0.8.21. Kicking sequences and a normal running game clock are not supported practice features.

Move old `SituationalPractice.dll` outside Plugins and keep its data. Disable COT's Expanded Practice module if using the standalone beside COT. Use matched current modules: older practice helpers may not satisfy Beyond the Field's exact hook contract or Extra Settings' controller bridge.

Validation: the practice regression suites passed, including drive/defense/opponent/session/scrimmage/mode/start/first-down/diagnostics checks. The shared practice contract passed 5,009 ownership/mutation checks, and all-four package/coexistence fixtures passed. The helper matches COT 1.0.2 byte-for-byte. **Ace reported all four standalone releases verified working on November 9, 2026.** No live game was patched during these tests.

Source comparison: old tag `v0.8.18`, commit `0b3998949a63c842f02d0f05da4c5f66ecb22ad0`; current maintained source is pinned in `source-release.json`. Checked changes include `NativeRuntime.cs`, `NativeCompatibility.cs`, `DynastyControllerCompatibility.cs`, `PracticeRunner.cs`, `PracticeAction.cs` and `RuntimeFiles.cs`. Core drive/scoring policies are retained rather than advertised as newly introduced.

Stable promotion: the ZIP and DLL are unchanged from the tested preview. Enclosed preview labels describe the build-time status. Acceptance is user-reported for the tested setup; other game/overhaul combinations are not automatically certified.
