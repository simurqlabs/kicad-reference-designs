JLCPCB's two-layer design rules for KiCad 10

From Simurq Labs' Learn: https://simurqlabs.com/learn/jlcpcb-design-rules-kicad

To bring them into your board:
1. Unzip this folder anywhere, its three KiCad files together.
2. Open your board in KiCad 10's PCB Editor, then File > Board Setup.
3. Press "Import Settings from Another Board...", choose
   jlcpcb-2-layer.kicad_pcb in this folder, tick Design rule constraints, Net classes,
   Custom rules and Violation severities, then press Import Settings.
4. Press OK, then save the board. Inspect > Design Rules Checker checks it.

Net classes puts the class below in place of your board's classes, and Custom
rules clears your board's own rules before it reads these: leave either unticked
to keep yours, or paste your rules back below these.

What they hold:
- Board Setup's constraints at JLCPCB's published minimums for two-layer
  boards in 1 oz copper: 0.1 mm tracks and 0.1 mm clearance, 0.15 mm drills,
  0.25 mm vias with 0.05 mm of ring, 0.2 mm from a hole to copper,
  0.2 mm between via holes and 0.2 mm from copper to a routed edge.
- Custom rules for the stricter figures between some pairs:
  - SMD pad to SMD pad: 0.15 mm
  - plated hole to plated hole: 0.45 mm
  - plated hole to track: 0.28 mm
- A Default net class of 0.15 mm tracks and 0.15 mm clearance, and
  0.6 mm vias with 0.3 mm holes.
- Dangling tracks and vias, and holes too close together, as errors.

Read from https://jlcpcb.com/capabilities/pcb-capabilities. A fab revises its capabilities:
read its page again before you order.
