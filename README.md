# engineering-demos

Small, self-contained interactive engineering artifacts. Each is one HTML file, no build step, no
dependencies — open it in a browser.

## polycentric-knee.html

A kinematic simulation of a **four-bar (polycentric) prosthetic knee**. The four bars are the thigh
segment (the fixed ground link), an anterior and a posterior link, and the distal coupler that carries
the shank and foot.

What it actually computes, per animation frame:

1. **Vector-loop position analysis.** Given the input link angle, the distal coupler pivot is found by
   intersecting two circles — the loop-closure constraint of the linkage. The correct assembly branch is
   selected by preserving the sign of the coupler/link cross product from the initial pose.
2. **Instantaneous center of rotation (ICR).** The point about which the shank rotates relative to the
   thigh at that instant is the intersection of the two link lines. In a polycentric knee this center
   sits high and posterior near full extension, placing the ground-reaction line anterior to it so the
   knee resists buckling during stance, then migrates downward and forward through flexion for toe
   clearance during swing.
3. **Centrode.** The locus the ICR traces over the full range of motion — the standard way prosthetists
   characterize a knee's stability and gait behavior.

Drag the anterior/posterior link sliders to change the geometry; the linkage re-solves its valid range
of motion and re-traces the centrode live. The readouts report flexion angle, ICR height, and the
horizontal stability lever (ICR offset from the knee axis).

Built with Claude (Fable 5) as a study in getting an AI model to reason about a working physical
mechanism rather than just render one.

## laparoscopic-handle.html

A parametric **laparoscopic instrument grip** that regenerates its 3D geometry from a single surgeon
hand measurement and exports a print-ready STL: an end-to-end "generative design to manufacturable part"
pipeline in one file, no libraries.

What it actually computes:

1. **Ergonomic scaling law.** Hand length sets the optimal cylindrical grip diameter via a published
   relationship (diameter = 0.197 × hand length; Kong & Lowe, *Int. J. Ind. Ergon.* 2005), corroborated
   within ~1 mm by a laparoscopic-specific rule fit to 135 surgeons (diameter = palm length / 2.967;
   Gonzalez et al., *Appl. Sci.* 2018).
2. **Procedural geometry.** The grip is generated as a contoured surface of revolution (proximal dome,
   finger grooves, distal neck to the shaft collar), then passed through an orientation pass that makes
   the mesh watertight and consistently outward-wound — a clean solid for slicing.
3. **From-scratch rendering.** A small software renderer (orbit, two-sided Lambert shading, painter's
   depth sort) draws it with no 3D library, in keeping with this repo's no-dependency rule.
4. **Binary STL export.** The current grip is serialized to a valid binary STL (verified byte-exact)
   that drops straight into a slicer.

The point it makes: across the 5th-percentile-female to 95th-percentile-male hand, the optimal diameter
spans only ~32–41 mm, so a single one-size handle (built near the median-male 38 mm) is ~11–17% oversized
for a small-handed surgeon — the same population reporting ~74–77% musculoskeletal injury (Alleblas 2017;
Dabekaussen 2024). Toggle "show one-size handle" to see the mismatch directly. The design-envelope panel
frames the FDA reality: a generative design is cleared by validating the bounded design *space*, not each
unique output (manual surgical instruments are Class I, 510(k)-exempt under 21 CFR 878.4800).

Every empirical constant lives in one `CONFIG` block and was fact-checked against primary sources before
being hard-coded. Built with Claude (Fable 5).
