# Coffee Waste Briquette Press

An open-source bench press that compacts spent coffee grounds into solid briquettes.

<!-- Add a photo or CAD render at images/machine.png, then uncomment:
![The machine](images/machine.png)
-->

---

## What it is

Cafés and offices throw away spent coffee grounds by the kilogram. Wet grounds sent to
landfill decompose without oxygen and release methane; the same material, dried and
compacted, burns as a solid fuel.

This machine is the compaction step. A 24 V electric linear actuator drives a piston into
a split mould loaded with wet grounds. Water is forced out through a perforated plate in
the base of the mould and collected in a tray. The operator slides the mould out, splits
it in two, and the briquette drops free.

Everything is bolted, not welded or glued. Every part comes apart with ordinary tools and
standard M12 hardware, and the actuator is a commodity unit that can be replaced without
touching the frame.

**Status: working prototype, developed as a university project.** The structural design is
analysed and the machine is buildable from the files here, but briquette durability has
not yet been validated by a physical press campaign. See [Open questions](#open-questions)
before you build one.

## Specifications

| | |
|---|---|
| Charge | ~10 g wet spent coffee grounds per cycle |
| Briquette | ~5–8 g, cylindrical |
| Working force | 3,000 N (actuator rated to 6,000 N) |
| Actuator | 24 V DC, 50 W, 50 mm stroke |
| Dwell | Operator-held; 10 s baseline, under test |
| Frame | C45 steel, four-column |
| Control | Two push buttons wired in series (two-hand interlock) |
| Build cost | 3,406,000 ₫ ≈ €119 at 28,583 ₫/€ |
| Licence | CERN-OHL-S-2.0 |

## Repository map

```
.
├── README.md                     this file
├── LICENSE                       CERN-OHL-S-2.0, full text
├── cad/
│   ├── native/                   .scdoc — ANSYS SpaceClaim source models
│   ├── step/                     .stp — neutral 3D geometry, incl. Final_Assembly.stp
│   ├── drawings/                 dimensioned 2D drawings, PDF
│   └── dxf/                      same drawings as DXF, for CAM
├── bom/
│   └── Bill_of_Materials.xlsx    structured BOM + costed BOM with suppliers
├── electrical/
│   └── Control_Circuit.png       24 V reversing circuit and safety interlock
└── docs/
    ├── Assembly_Guide.pdf                    ballooned section view, item list, build order
    ├── User_Guide.md                         operation, cleaning, maintenance, safety
    ├── Concept_Report.docx                   function structure, morphology, concept selection
    ├── Feasibility_Report.docx               procurement, manufacturability, budget, risks
    ├── 6000N_Press_Structural_Analysis.docx  load paths and safety factors
    └── Circularity.md                        wear parts, repair, reuse, end-of-life
```

### On the CAD format

The machine was modelled in **ANSYS SpaceClaim**, and this repository publishes the design
in both formats:

- `cad/native/` — the SpaceClaim `.scdoc` source models, the format the design was authored in.
- `cad/step/` — STEP exports, readable by any CAD system.

SpaceClaim is a *direct* modeller: there is no feature tree and no parametric history.
Geometry is edited by pushing and pulling faces on the solid itself. One practical
consequence is that the STEP files carry essentially the whole design — importing
`cad/step/` into Fusion, Onshape, FreeCAD or any other direct modeller leaves you able to
edit the geometry very nearly as freely as we can in SpaceClaim. With a history-based CAD
system such as SolidWorks or Inventor, exporting to STEP would discard the design intent;
here it does not.

So if you do not have SpaceClaim, which is expensive proprietary software, start from
`cad/step/`. You are not working with a second-class copy.

## How to start

1. Read `docs/Concept_Report.docx` and `docs/Feasibility_Report.docx` first. They explain
   why the machine is shaped the way it is. The part names used there are the same ones
   used in the BOM, the drawings and the CAD files throughout this repository.
2. Open `bom/Bill_of_Materials.xlsx`. The **BOM** sheet is the structure; the
   **Costed BOM** sheet carries prices, suppliers, part numbers and materials. Prices are
   Vietnamese, November 2026 — treat them as a guide, not a quote.
3. Send `cad/drawings/` to a machine shop for the made parts, and order the purchased parts
   from the Costed BOM. `cad/dxf/` holds the same drawings as DXF if the shop wants to pull
   geometry straight into CAM — check the scale on import, DXF carries no units.
4. Build it with `docs/Assembly_Guide.pdf`. The ballooned Section A-A drawing on page 1
   and its item list are the reference for every step.
5. Operate it with `docs/User_Guide.md`. **Read the safety section before switching it on.**
6. Wire it from `electrical/Control_Circuit.png`.
7. Check `docs/6000N_Press_Structural_Analysis.docx` before changing any load-bearing part.

## Making the parts

Most of the machine is turned, milled and drilled C45 steel plate and bar — nothing
exotic, no CNC strictly required, though it makes the plates faster. The perforated filter
plate is drilled, not laser cut: at Ø1 mm holes in 2 mm steel the aspect ratio is routine
for a drill and impossible for a laser. The catch tray is 3D printed.

The only purchased functional parts are the linear actuator kit, two press buttons and
standard M12 hardware.

## Safety

This machine develops 3,000 N. The two-button interlock exists so that both of the
operator's hands are occupied and away from the piston for the whole stroke; the buttons
are wired **in series**, so releasing either one stops the stroke immediately. Do not
rewire them in parallel, do not tape one down, and do not add a latching timer that keeps
the press live after the buttons are released.

## Open questions

Known gaps, stated plainly so nobody builds on an assumption we have not tested:

- **Briquette durability is unvalidated.** The literature shows raw spent coffee grounds
  failing durability tests without a binder. We lean toward no binder; tapioca starch at
  7.5% is the documented fallback. A physical press campaign is needed to settle it.
- **Dwell time is a starting point, not a result.** 10 s is what we run; the one
  coffee-waste study we found used 180 s.
- **Piston-to-mould concentricity** depends on frame and clevis-pin tolerances stacking
  favourably. Measure it on the built frame.
- **No drying stage.** The press removes free water only. Briquettes must be air-dried
  before burning.

## Licence

Licensed under the **CERN Open Hardware Licence Version 2 – Strongly Reciprocal**
(`CERN-OHL-S-2.0`). The full text is in [LICENSE](LICENSE).

In short: you may use, study, modify, manufacture and distribute this design and products
made from it, provided that you keep the licence notices, state your changes, and release
any modified design under the same licence. There is no warranty of any kind.

```
SPDX-License-Identifier: CERN-OHL-S-2.0
```

**Documentation Location:** `https://github.com/augustus981/gpe_project`

As required by section 3.3 of the licence, this is where the complete source of the design
is kept available. If you distribute a modified version, you must provide the location of
your own complete source in the same way.

## Circularity

Wear parts, repair strategy, reuse, end-of-life and the role of spent coffee grounds are
documented in [docs/Circularity.md](docs/Circularity.md).

## Credits

<!-- Add team member names here -->
Developed as a project for Circular Open Design, Global Production Engineering and
Management, Technische Universität Berlin.
