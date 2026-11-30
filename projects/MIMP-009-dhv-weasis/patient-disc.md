---
name: patient-disc
description: "Patient CD/DVD writing for DHV + DH Cardiac Workstation; P1-P4 done 2026-11-29; Viewer v2.0.6 live at Nexus; owed: no-DH-PC open + QR"
metadata:
  node_type: memory
  type: project
  originSessionId: ca006585-18e9-4d53-a70f-64cf09c666e6
  modified: 2026-11-29T02:37:56.148Z
---

Patient Disc work: DHV's inherited "CD/DVD Image" export produced discs whose viewer never opened (wrong exe name
`Weasis.exe`, licence check closes it, no burner, whole install copied, Weasis branding). Grilled 2026-11-28/29;
decisions 1-10 locked. **P1 Disc mode committed (`665ab54a6`); P2 Write Patient Disc built (Sonnet) + Opus-checked +
live-verified + committed (`06fb89d2e`) 2026-11-29; user's phone scanned the disc QR and WhatsApp opened with the message (mounted .iso opens with no licence; isoburn stays open until closed, then DHV deletes the
temp .iso). P3 Help banner committed `83b764402` 2026-11-29 (decisions 11-12: closable with ✕, a Help button at the
toolbar's right end brings it back; user confirmed phone scan + WhatsApp button). P4 done same night at Nexus over remote access:
v2.0.6 (decisions 13-17: disc named `<patient>-DHV`, 64-bit installer, [InstallDelete] old jars, PrepareToInstall
drops a stale 32-bit unins000) installed, real cath DVD burned (258 MB thanks to JPEG-LS) + verified + opened.
Owed: open a Nexus disc on a PC with no DH software and scan its QR. Earlier plan text: P4 field test at Nexus ([[nexus-cardiac-site024]]). Built per [[feedback-sonnet-builds-opus-verifies]].

Resume file (authoritative): `DHDicomViewer/dh-dicom-viewer/docs/PatientDisc/README.md`. ADR-0026 (licence-free Disc
Viewer, restricted in code). Shared by both products ([[dh-cardiac-workstation]]).

Non-obvious:
- The packaged `DHDicom.cfg` (40 bundle jars on the classpath) makes the launcher silently skip ALL startup commands,
  so a disc never opens its images. P2 must write the disc's own cfg with only `weasis-launcher.jar` + `felix.jar`
  (user chose disc-only fix, decision 10). Installed DHV has the same defect, parked (see [[dhv-build-pipeline-traps]]).
- Live-testing a disc copy: clear `~/.dhdicomviewer/cache-F807F5C1` after swapping a jar, or Felix serves the old one.
- A Viewer reinstall at Nexus reverts the JPEG-LS-first Delivery Format; re-apply it after P4's install.
- The Help banner talks to patients (user reversed a sales banner same day); WhatsApp number +8801671482679 is baked
  into every disc for years.

**Why:** Nexus needs patient DVDs badly; discs are never updated once handed out.
**How to apply:** start from the README's Build plan; don't re-grill decisions 1-17.
- Committing from a file that also holds other uncommitted work: build the HEAD+hunk version, `git hash-object -w` +
  `git update-index --cacheinfo` (no interactive add here). HEAD's WeasisWin won't compile against the working-tree
  weasis-core (SMALL_DICOMIZER removed, uncommitted ADR-0020) - pre-existing, not a banner defect.
- Viewer-only installer before v2.0.6 was 32-bit: a plain double-click went to Program Files (x86) at bundle sites
  (the bundle passes /DIR and deletes the child's Add/Remove entry). Silent installs need /LICENSE= and overwrite
  C:\ProgramData\DHDicomViewer\license.dhvlicense - pass a copy of the real one when testing on the dev PC.
- Windows' "Temporary Burn Folder" (%LOCALAPPDATA%\Microsoft\Windows\Burn\Burn) is where stray "files waiting to
  be burned" come from; the Save box may remember it.
