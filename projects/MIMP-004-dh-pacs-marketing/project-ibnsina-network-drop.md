---
name: project-ibnsina-network-drop
description: "Ibn Sina Siemens-to-DHV transfer drops (TTL 125) - cause found (loose plug on the DH-to-Siemens cable), WS1 tracker built but not installed as of 2026-12-06"
metadata:
  node_type: memory
  type: project
  originSessionId: 591d3a6e-5b90-4ee4-8007-266d5870aa75
  modified: 2026-12-05T18:45:00.968Z
---

Case record: `docs/ibn_sina_hospital_network_problem/FINDINGS.md`; tracker in its `tracker/` folder.

TTL 125 on `ping` to the CT does NOT mean a hung switch. It means the Siemens uplink on the DH switch is dark and Windows has fallen back to the hospital card, reaching the CT through 3 hospital routers. Reproduced on site 2026-12-05 by pulling that cable. The plug would not light in a second port until it was worked, so the plug is the likely cause.

**Why:** the user first believed the TP-Link switch hangs under load. A power cycle clears any fault, so "restart fixes it" proved nothing. The pull test did.

**How to apply:** on resume, install the tracker on WS1 one step at a time (copy the folder → `-DryRun` as admin → install → confirm the task, one running copy, the START row). Install it before the re-crimp with hospital IT. Success = no LINK_DOWN rows for a week after the re-crimp. On WS1 and WS3 the adapter names are swapped: "Internet_connection" / "Hospital" is the modality card.
