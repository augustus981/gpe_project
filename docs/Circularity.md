# Circularity

How this machine is meant to behave over its life: what wears out, what can be fixed, what
can be reused, and what happens to it at the end. Where a design choice works against
circularity, it is stated rather than hidden.

---

## 1. The feedstock: spent coffee grounds

Spent coffee grounds are a high-volume, concentrated, single-stream waste. A café
generates them in one place, in one material, every day — which is exactly the condition
that makes a waste stream worth recovering.

Sent to landfill, wet grounds decompose anaerobically and release methane, a greenhouse
gas far more potent than CO₂ over a 20-year horizon. They are also heavy with water, so
hauling them wastes transport fuel in proportion to the moisture.

Compacting them on site addresses both. Pressing drives out free water, which cuts
transport mass. The briquette that results is a solid fuel that displaces charcoal or
firewood — and unlike charcoal, the carbon in it was in the atmosphere a growing season
ago, not a geological age ago.

What the machine does **not** do is close the loop by itself. It is one step in a chain
that also needs collection and drying. See [section 6](#6-what-this-machine-does-not-solve).

## 2. Wear parts

Designed on the assumption that some parts are consumed and others are not. The consumed
ones are cheap, standard, and reachable without dismantling the machine.

| Part | Wear mechanism | Expected service | Replacement |
|---|---|---|---|
| Filter plate | Holes clog with fines; faces abrade | Shortest-lived part in the machine | Lifts out of the mould base; re-drill or make a new one from offcut |
| Mould halves | Bore polishes, then scores | Long | Re-machine the bore oversize, or make a new pair |
| Clevis pin | Rotates under reversing load; wears oval, develops play | Long if hardened and ground as specified | Drop-out pin, standard stock |
| Linear actuator | Finite cycle life; gearbox and screw wear | Manufacturer-rated | Commodity unit, unbolts from the frame |
| Press buttons | Contact wear | Very long | Standard M16 panel buttons |
| Catch tray | Impact and staining | Cosmetic | Reprint from the STL |

The frame — plates, columns, fasteners — is not a wear item. Under normal use it outlasts
everything mounted to it.

**Design intent: the filter plate is the sacrificial part.** It is the component that
meets the wet, abrasive material most directly, so it is deliberately the simplest and
cheapest thing in the machine to replace. A clogged filter should never mean a scrapped
mould.

## 3. Repair

Four decisions make this machine repairable, and they were taken for that reason:

**Bolted, not welded or glued.** Every joint comes apart. No adhesive anywhere, no
permanent assemblies. A welded frame would have been cheaper and quicker; it would also
have made every subsequent repair a cutting job.

**Standard fasteners only.** M12 hex nuts and spring washers, nothing proprietary. Any
hardware shop, anywhere, any decade.

**No special tools.** Spanners and hex keys. Nothing that has to be bought from us.

**The actuator is a module, not an integration.** It mounts on a clevis pin and a bolted
support. When it fails — and it will fail before the frame does — it unbolts and a
replacement goes in, without touching the structure, the mould or the control circuit.

**Diagnosis is visible.** The machine has no enclosure and no electronics beyond two
switches in series. Anyone can see what is happening, and the control circuit can be
understood from the diagram in `electrical/` in a couple of minutes. There is no firmware
to be abandoned and no board to become unobtainable.

**Spares are drawings, not stock.** Because the drawings and CAD source are published
under CERN-OHL-S-2.0, a spare part is never discontinued. A local machine shop can make
any component in this machine from the files in this repository — including after we stop
maintaining it.

## 4. Reuse and repurposing

**The frame is generic.** Strip the mould and what remains is a four-column bench press
with a 3,000 N actuator and a two-hand safety interlock. That is a useful machine on its
own — it is only a *coffee* press because of what is bolted to the lower plate.

**The mould is the application.** Change the mould and the same frame compacts sawdust,
rice husk, shredded paper or garden waste. Changing the briquette shape means one new
part, not a new machine.

**Design for second life:** the mould interface is a plain bolted plate, deliberately not
a custom coupling, so that adapting the machine does not require reverse-engineering a
fitting.

## 5. End of life

**Steel: fully recyclable.** C45 is plain carbon steel with no exotic alloying. It goes
into ordinary scrap streams and comes back as steel, indefinitely, with no downcycling.
The frame is the overwhelming majority of the machine's mass, so the machine as a whole is
close to fully recoverable.

**Material separation is trivial.** Because the machine is bolted, taking it apart into
clean material fractions at end of life takes minutes and needs no cutting: steel to steel
scrap, the plastic tray to plastic, the actuator to WEEE.

**The catch tray is mono-material.** A single printed plastic, no inserts, no fasteners
moulded in. Recyclable as-is or reprintable from the published STL.

**The actuator is the problem part.** It is a sealed assembly containing a motor,
gearbox, lead screw, electronics and lubricant. It cannot be separated into clean
fractions without dismantling, and in practice it goes to electronic waste. This is the
least circular component in the machine, and it is a purchased part we do not control.

### Honest tension: the chrome plating

The structural analysis specifies **hard chrome plating** on the columns and ground
surfaces elsewhere, for wear resistance and a clean sliding fit.

Chrome plating works against circularity on two counts. The process itself is
environmentally costly and, in its traditional form, uses hexavalent chromium — a
regulated carcinogen requiring controlled handling and effluent treatment. And a plated
surface is a second material bonded to the steel, which complicates clean recycling.

We have not resolved this. The honest options:

- **Accept it** where sliding contact genuinely demands it, and plate nowhere else.
  Chrome only on surfaces that actually slide.
- **Substitute** nitriding or a phosphate conversion coating — lower performance, far less
  problematic at end of life.
- **Omit it** and accept faster column wear, treating the columns as a wear part with a
  stated service interval instead of a permanent one.

For a machine built in small numbers and operated gently, **omitting the plating is
probably the right call**, and we would rather state that openly than publish a
specification we have not interrogated.

## 6. What this machine does not solve

A circularity claim is only as good as its honesty about the boundary.

**No drying.** The press removes free water. It does not remove bound moisture. Grounds
arrive at roughly 60% moisture and a briquette needs to get below about 15% to burn
cleanly, so air-drying or a dryer is still required downstream. Drying is often the most
energy-intensive step in the whole chain, and we have not addressed it.

**Shelf life.** Undried briquettes mould within days. Without drying, the output is
perishable.

**Throughput.** At 5–8 g per cycle, this machine cannot keep pace with the daily output of
even a single café. It is a demonstrator, not an industrial solution. Real throughput would
need a different machine architecture — a screw extruder, which compacts continuously and
whose friction heat partly dries the material.

**Scaling.** We expect this design to scale by **replication**, not by enlargement. That
is why it is published under CERN-OHL-S-2.0: anyone with access to a machine shop and
local steel can build one and must keep their improvements open. Distributed local
manufacture of a small machine fits the circular premise better than shipping units from
one factory.

## 7. Summary

| Principle | How it shows up here |
|---|---|
| Design for disassembly | Fully bolted, no adhesives, standard fasteners |
| Design for repair | Modular actuator, visible circuit, no firmware, no special tools |
| Design for wear | Filter plate is the deliberate sacrificial part |
| Spare part availability | Drawings and editable CAD published, not just exports |
| Material recovery | Predominantly plain carbon steel, trivially separable |
| Design for reuse | Generic press frame; application lives in the swappable mould |
| Known weaknesses | Chrome plating, sealed actuator, no drying stage, low throughput |
