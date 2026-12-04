# Campaign 2026-12-placement

The campaign of `../2026-10-placement` with the Koppar rows re-run on 2026-12-03. Every other
router's file is carried over from it unchanged; none was re-run.

Every router got the placement only: tracks, vias and copper zones removed, keepout areas kept,
every net (ground included) left to the router; 1200 s per board, one workstation, KiCad
10.0.4 as referee. Runs on 2026-10-14 and 2026-10-15; the Koppar rows, both
modes, on 2026-12-03, from the build in production that day; the Zap! rows on 2026-10-19, from
its 2026.10.14.78 release.

- Freerouting 2.5.0, tscircuit 0.0.979, KiCad Routing Tools 0.1.9, TraceMaker 0.9.0 and Zap!
  were run with this repository's harness.
- Koppar is a hosted service; its boards were produced on the same machine, from the same
  fetched boards, and scored by the same collector. It was run in two modes, both reported:
  `koppar` keeps every via out of pin pads (the default; the board needs no special fab
  process), and `koppar_filled` lets vias sit in pin pads, for a board ordered with filled and
  capped vias (the extra-cost process the via-in-pad column refers to).
- The Koppar rows were re-run on 2026-12-03 (one run per board, as before), from the build in
  production that day; the 2026-10-21 rows are in `../2026-10-placement`.
- The 2026-12-03 build pours ground and stitches the pours together with vias, which the
  2026-10-21 build did not, and `vias` counts them. The stitching vias (the ones KiCad marks
  free, tying pours together), default / filled vias: pic-programmer 431 / 431, rp2040-minimal
  42 / 40, pico-vga 108 / 103, cm5io 663 / 690, rk3328-som-evb 645 / 650, scalenode-cm4
  627 / 633, stmp157-som-evb 755 / 735, imx8mp-som-evb 186 / 769.
- Zap! (Mutual Solutions, hosted; service 2026.10.14.78, router r95cf716) was run with
  `harness/run.py zap`, one board at a time: `fab_floor=board`, `minutes=20` (its time is the
  job's run on the service, without queue, upload or download, so the whole cap is routing
  time), service defaults otherwise, polled to the end. Every board came back inside
  the cap; on the five 4-layer carriers it stopped when its next attempt could not finish in
  time (`time_budget.stopped` = `time`). Job IDs are in `zap.json`.
- How the other routers' rows were produced, in full: `../2026-10-placement/NOTES.md`.
- `finishedAtS`: when a tool reached the board it returned (Koppar: the first time the scored
  board's count was reached; Freerouting: its best-scoring pass; TraceMaker: its winning
  variant's end, an upper bound since a finished variant keeps cleaning up until the limit;
  tscircuit, KiCad Routing Tools and Zap!: their run time). `seconds`: how long the run took.
- Koppar's `seconds` are the pipeline's own run time, without upload or queue (longest row
  952 s); Zap!'s are its run on the service. A Zap! board returned after the cap would be scored
  and marked late; none was.
- Vias in pin pads (SMD pads under 2 mm across, counted with `scripts/habits.py`): a via there
  needs a filled and capped via at the fab, and KiCad's DRC does not flag a via in its own
  net's pad. Koppar 0 on every board but scalenode-cm4 (1); Koppar (filled vias) 0 to 398;
  TraceMaker (its defaults) 14 to 200 per board; KiCad Routing Tools 0 to 61; Freerouting,
  tscircuit and Zap! 0 to 1. `viasInPinPads` in each tool's results.
- Not scored: plane integrity. TraceMaker, Freerouting, tscircuit and KiCad Routing Tools pour
  no planes (ground is routed as tracks); Koppar and Zap! pour ground planes.
