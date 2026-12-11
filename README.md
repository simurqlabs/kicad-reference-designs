# KiCad reference designs and fab rules

From [PCB Agent](https://simurqlabs.com), Simurq Labs' autonomous AI PCB design agent.

## JLCPCB's design rules for KiCad 10

[`fab-rules/jlcpcb-2-layer`](fab-rules/jlcpcb-2-layer) holds JLCPCB's two-layer design rules as a board to import into KiCad 10:

- Board Setup's constraints at JLCPCB's published minimums for two-layer boards in 1 oz copper: 0.1 mm tracks and 0.1 mm clearance, 0.15 mm drills, 0.25 mm vias with 0.05 mm of ring, 0.2 mm from a hole to copper, 0.2 mm between via holes and 0.2 mm from copper to a routed edge.
- Custom rules for the stricter figures between some pairs: SMD pad to SMD pad 0.15 mm, plated hole to plated hole 0.45 mm, plated hole to track 0.28 mm.
- A Default net class of 0.15 mm tracks and 0.15 mm clearance, and 0.6 mm vias with 0.3 mm holes.
- Dangling tracks and vias, and holes too close together, as errors.

KiCad 10.0.6's design rules checker finds nothing on the folder's board and flags the stricter cases on a board made of them.

To bring them into your board:

1. Keep the folder's three KiCad files together.
2. Open your board in KiCad 10's PCB Editor, then **File > Board Setup**.
3. Press **Import Settings from Another Board...**, choose `jlcpcb-2-layer.kicad_pcb`, tick Design rule constraints, Net classes, Custom rules and Violation severities, then press **Import Settings**.
4. Press **OK**, then save the board. **Inspect > Design Rules Checker** checks it.

Net classes puts the folder's class in place of your board's classes, and Custom rules clears your board's own rules before it reads these: leave either unticked to keep yours, or paste your rules back below these.

Each figure, where it comes from and what it costs at the fab: [JLCPCB design rules in KiCad: a tested DRC file](https://simurqlabs.com/learn/jlcpcb-design-rules-kicad). The same folder as a zip: [jlcpcb-kicad-rules.zip](https://simurqlabs.com/learn/files/jlcpcb-kicad-rules.zip).

The figures were read from [JLCPCB's capabilities page](https://jlcpcb.com/capabilities/pcb-capabilities). A fab revises its capabilities: read its page again before you order.

## Reference boards

Boards PCB Agent designed will follow here, each as a job delivers it: its KiCad project, Gerber and drill files, BOM and placement file.

## Licence

Copyright 2026 Simurq Labs. Licensed under the CERN Open Hardware Licence Version 2 – Permissive ([CERN-OHL-P-2.0](LICENSE)). Provided as is, without any warranty: see the licence's section 5.

Source location: https://github.com/simurqlabs/kicad-reference-designs
