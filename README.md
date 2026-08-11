# NEC Neonatal Monitoring Device

A hitch-like mechanical monitor that gives NICU nurses exact abdominal bloating measurements in patients with necrotizing enterocolitis, replacing the measuring-tape assessments that currently drive escalation decisions.

**Stack:** SolidWorks · FEA · simulated force-exertion testing · 3D modeling · integrated electronics · digital readout
**Context:** Medical Device Innovation Project, Texas A&M University — March 2026 – April 2026
**Outcome:** Design and validation results presented to 200+ attendees

---

## The problem

Necrotizing enterocolitis is one of the most serious gastrointestinal emergencies in premature infants, and abdominal distension is a primary early sign. The standard bedside measurement is a nurse with a measuring tape around the infant's abdomen. That method has real problems: tension varies by who's holding the tape, landmark placement drifts between measurements and between shifts, and the resulting trend line — the thing clinicians actually act on — carries the noise of every one of those inconsistencies.

For a condition where the escalation decision depends on whether distension is *increasing*, measurement noise is not a minor inconvenience.

## What was built

A hitch-like latch mechanism designed in SolidWorks that seats against the infant's abdomen and converts distension into a mechanical displacement, with electronics synced to the latch producing an exact reading on a simple bedside display.

Two design constraints drove everything:

- **Bedside critical care context.** The device sits on a premature infant in a NICU. Geometry was refined across five iterations specifically against critical-care constraints — accessibility, footprint, and the practical reality of a nurse applying it during a routine check.
- **Patient safety under load.** Any device contacting a neonatal abdomen must not exert harmful force. This was verified rather than assumed.

## Validation

Patient safety was verified through **finite element analysis** and **simulated force-exertion testing** on the 3D-modeled assembly, characterizing the loads the mechanism transmits to the patient across its operating range before any physical contact was contemplated.

## Design iteration

| Iteration | Focus |
| --- | --- |
| 1 | Baseline hitch mechanism concept and displacement principle |
| 2 | Geometry sized against neonatal abdominal dimensions |
| 3 | Latch refinement for single-handed nurse application |
| 4 | FEA-driven changes to reduce transmitted force |
| 5 | Electronics integration into the latch; display readout |

## Why the electronics live in the latch

Integrating the sensing into the latch mechanism itself — rather than bolting a separate sensor onto a mechanical device — means the measurement is taken at the point of displacement. There's no linkage in between to introduce its own compliance and error. The nurse gets a number, not a tape reading that needs interpretation.

## Repository contents

```
cad/
  parts/            SolidWorks part files (.SLDPRT)
  assemblies/       Device assemblies (.SLDASM)
  drawings/         Technical drawings and PDF exports
  step/             Neutral-format STEP exports
analysis/
  fea/              FEA setup, boundary conditions, results
  force-testing/    Simulated force-exertion test cases and outputs
electronics/
  schematics/       Sensing and display circuit
  firmware/         Readout firmware
docs/
  iteration-log.md  Per-iteration changes and rationale
  presentation/     Design and validation presentation materials
  images/           Renders and prototype photos
```

## Status and limitations

This is a student design project, not a cleared medical device. It has not undergone clinical testing, human subjects review, or regulatory submission. Validation to date is computational — FEA and simulated force exertion — and the natural next step is benchtop testing against a physical neonatal abdominal phantom, followed by repeatability characterization against the measuring-tape baseline it aims to replace.

## License

MIT — see [LICENSE](LICENSE).
