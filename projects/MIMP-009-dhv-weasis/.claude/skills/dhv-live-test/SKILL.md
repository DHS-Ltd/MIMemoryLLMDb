---
name: dhv-live-test
description: Live-test a DHV (DH DICOM Viewer / DH Cardiac Workstation) change through the packaged DHDicom.exe on the dev PC - workstation copy with fresh jars, Patient Disc copy or a written .iso mounted as a DVD, with or without a licence, driven by screenshots and clicks. Use after a build (or after a Sonnet build, as the Opus check) whenever a change must be proven in the real app, not only in unit tests.
---

# DHV live test

Proves a change in the app the user actually runs. Unit tests are not enough here: P1 of the Patient Disc work
found a defect (the packaged 40-jar classpath silently skips startup commands) that only `DHDicom.exe` shows,
never `java -cp`.

Helpers: `dhv-live-test.ps1` beside this file. Dot-source it at the start of every PowerShell call:
`. "E:\DHV-Weasis\.claude\skills\dhv-live-test\dhv-live-test.ps1"`. Put copies, screenshots and ISOs in the
session scratchpad (`-Root <scratchpad>\ws` etc.), never on the Desktop or in the repo.

## Steps

1. **Build** the changed modules: `mvn -o -q -pl <modules> clean install` (always `clean`: the IDE writes stale
   classes into `target/classes`). Never run weasis-core's tests (old unrelated failures). Check the change is in
   the jar (`javap -c` on the class, or `jar tf`).
2. **Make a copy** of the packaged app with the new jars:
   `New-DhvTestCopy -Root <scratch>\ws -Modules 'weasis-launcher','weasis-core','weasis-base/weasis-base-ui',...`
   - It prints `same=True` per swapped jar and clears that copy's Felix cache (without that, Felix serves the old
     bundle). List every module whose code changed since `jpkg-out5` was packaged, not only today's.
   - Patient Disc without going through "Write Patient Disc": add `-Disc` (2-jar cfg, marker, test CT in `DICOM\`)
     and `-Marker <file>` for a marker with Help details.
   - The real disc path: in a workstation copy, right-click a series > "Write Patient Disc..." > "Save as .iso
     file", then `Mount-DhvIso <iso>` gives the drive (e.g. `F:\`).
3. **Start it**: `$from = Get-DhvBootLogSize; Start-DhvCopy -Exe <copy>\DHDicom.exe [-NoLicence]`.
   Workstation = this PC's real licence (`C:\ProgramData\DHDicomViewer\license.dhvlicense`, a SITE004 site
   licence, so hospital "Ibn Sina Hospital", site code SITE004). A disc or "patient PC" test needs `-NoLicence`.
   Then `Wait-DhvBootLog -Pattern 'Disc mode|License|Starting' -From $from` (launcher lines only; bundle logs go
   to the console, not the file).
4. **Load test data** (workstation): the Import toolbar button > "Local Device" > click the Folders field >
   `Send-DhvText "E:\DHV-Weasis\TestData\CTHeadAxialDicom"` > "Import and Close". The CT: patient
   "Austrialian", ID 8775070, 93 slices, Institution "GDCM Hospital".
5. **Drive and look**: `Save-DhvShot -Under <copy> -Path <scratch>\x.png` then Read the PNG;
   `Invoke-DhvClick -Under <copy> -X .. -Y .. [-Right]`; `Send-DhvText -Under <copy> -Text ..`.
   Menus: click the menu title, then `Move-DhvPointer` onto the submenu entry (a jump straight there closes it).
   Always screenshot before choosing coordinates; positions move with dialogs and window state.
   **The user works on this PC while you test** (WhatsApp, browser). `-Under` brings the DHV copy to the front and
   the helpers refuse to click or type unless the foreground window is that copy: keystrokes into a chat could send
   a message. If a screenshot shows any of the user's own windows, delete it and do not describe it. Tell the
   user before driving the screen.
6. **Clean up**: `Stop-DhvCopies -Under <copy folder or F:\>` (only what you started; never stop java/DHDicom by
   name), `Dismount-DhvIso <iso>`. Close Windows' burner with its Cancel button.

## Facts that cost time before

- `DHDicom.exe` starts a child JVM; `jcmd` must target the child (`jcmd -l`). The jlink runtime has no java.exe.
- Windows' Disc Image Burner (`isoburn.exe`) stays open until closed; on this PC it says "A disc burner wasn't
  found" (no optical drive). A mounted `.iso` is read-only like a real disc.
- A licence error at start shows as a dialog, not in `MainWindowTitle`; take a screenshot.
- Report the proof (screenshot facts, log lines, file listings) in chat. "Verified" only for what was seen.
