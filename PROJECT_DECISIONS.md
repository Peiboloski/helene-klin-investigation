# Project Decisions

## Preferences
- The kiln investigation should persist across turns as a local project, not only as a one-time chat answer.
- User-facing reports should be saved as HTML deliverables in `outputs/`.
- Keep source evidence and assumptions explicit because the electrical data is indirect and may be ambiguous.

## Decisions
- 2026-06-24: Treat the kiln under investigation as a ROHDE TE 95 S / TE 95 SX class toploader unless the nameplate later proves otherwise.
- 2026-06-24: Treat the installed controller as an Enitherm / L3M E998v based on the provided controller photo and manual link.
- 2026-06-24: Build the first diagnostic report around facts, observations, plausible causes, and a practical monitoring/test strategy.
- 2026-06-24: Save local report assets under `outputs/kiln-report-assets/`.
- 2026-06-24: Treat remote monitoring as part of the project scope, with visibility/logging prioritized before any remote control.
- 2026-06-24: Do not recommend consumer smart plugs or small Wi-Fi relays for switching the kiln load; the kiln likely requires a rated high-current/three-phase solution installed by an electrician.
- 2026-06-24: Track outdoor heat, workshop heat, and controller proximity as a plausible contributing factor because the E998 includes an ambient-temperature error and the controller is close to the kiln.

## Open Questions
- What exact kiln nameplate data applies: voltage, phase count, rated current, serial number, year, and whether it is TE 95 S, TE 95 SX, or a special-voltage variant?
- What exact firing program was used for each event: program number, segment temperatures, segment durations, holds, and any chained segments?
- Which pair of energy screenshots is confirmed as the normal firing and which pair is confirmed as the failed firing?
- Did the controller display go completely dark during failures, or did only the heating output switch off while the display stayed powered?
- Were any E998 error codes shown after the failures, especially Er.02, Er.03, Er.13, Er.23, Er.33, Er.43, or thermocouple errors?
- What is the electrical installation: breaker rating, differential type/rating, cable length/section, CEE socket rating, any extension/adapters, and subscribed kVA?
- Does the site have photovoltaic production, and can net import/injection data be exported at finer resolution than the screenshots?
- Is there a budget/preference for monitoring hardware: simple Wi-Fi camera only, electrician-installed energy logger, independent thermocouple logger, or eventual controller replacement?
- Can the existing E998v controller's optional PC communication/memory function be used on this unit, or would remote curves require a modern controller replacement?
- What was the actual workshop temperature near the controller during the May 29-30 and June 19-20 firings?
- How close is the E998v controller/control cable/connector to the kiln body, and is there airflow around it during firing?

## Change Log
- 2026-06-24: Created the project decision log for the ceramic kiln diagnostic project.
- 2026-06-24: Created the first HTML diagnostic report in `outputs/ceramic-kiln-diagnostic-report.html`.
- 2026-06-24: Added remote monitoring and safe-control ideas to the HTML diagnostic report.
- 2026-06-24: Added a weather, room-heat, and controller-proximity section to the HTML diagnostic report.
- 2026-06-24: Added a test matrix to connect each proposed observation or measurement to the specific fault hypotheses it can distinguish.
