# User Guide — Coffee Waste Briquette Press

How to operate, clean and maintain the machine. For building it, see
[Assembly_Guide.pdf](Assembly_Guide.pdf).

---

## 1. Safety

**Read this before switching the machine on.**

The press develops **3,000 N**. That is enough to crush a finger without the motor
slowing.

- **Both buttons must be pressed together** for the piston to move. They are wired in
  series. This is not a convenience feature — it is what keeps both your hands away from
  the mould while the piston is travelling.
- **Release either button and the stroke stops immediately.** If it does not, stop using
  the machine and check the wiring.
- **Never tape, jam, or bypass a button.** Never rewire them in parallel.
- **Never reach into the mould area while the machine is powered.** Switch off at the
  supply before clearing a jam.
- Keep the work area dry. You are pressing wet material next to a 24 V supply.
- Do not operate with the catch tray removed.

## 2. Preparing the feedstock

- Use spent coffee grounds, fresh from the machine or from storage.
- Remove paper filters, cups, stirrers, plastic.
- Grounds should be **damp, not soaking**. If water pools when you squeeze a handful, let
  them drain first — the press removes free water, it is not a dewatering machine.
- Press within about two days of collection. Wet grounds go mouldy quickly.

## 3. Operating

**Charge is about 10 g of wet grounds per cycle**, producing a briquette of roughly 5–8 g.

1. **Check the machine is at rest.** Piston fully retracted, mould seated in its channel on
   the support plate, catch tray in place beneath.
2. **Load the mould.** Fill the cavity with about 10 g of grounds. Level the surface — an
   uneven charge presses to an uneven density. Do not overfill above the cavity rim.
3. **Press.** Press and hold both buttons. The piston descends and compacts the charge.
   Water is forced down through the filter plate into the catch tray.
4. **Hold through the dwell.** Keep both buttons held for the dwell period — **10 seconds**
   as a starting point. Longer dwell gives a more durable briquette. See
   [section 8](#8-known-limits).
5. **Release.** Let go of both buttons. The piston retracts.
6. **Eject.** Slide the mould out of its channel. Separate the two halves. The briquette
   drops free.
7. **Reset.** Close the mould, slide it back into the channel, empty the catch tray when it
   fills.

## 4. After pressing — drying

**A fresh briquette is not ready to burn.** It still holds most of its bound moisture.

Air-dry on a rack, spaced apart, somewhere ventilated and out of rain. Expect several days
to two weeks depending on humidity.

A briquette that is dry enough rings slightly when tapped and does not feel cool or heavy.
Burning one that is still wet gives you smoke, poor heat, and steam.

**Do not stack or bag briquettes before they are dry.** They will mould.

## 5. Cleaning

**After every session**

- Empty the catch tray and rinse it.
- Brush residue out of the mould cavity before it dries hard.
- Wipe the face of the cylinder head.

**Weekly, or whenever drainage slows**

- Separate the mould halves fully and clean both bore faces.
- Clean the filter plate. Coffee fines pack into 1 mm holes and the plate is the first
  thing to clog — see [section 6](#6-maintenance).
- Wipe down the columns. Dry them. Wet steel left standing will rust.

Do not soak the assembly or put any part in a dishwasher.

## 6. Maintenance

| Interval | Task |
|---|---|
| Every session | Empty the tray, brush the mould, wipe the cylinder head |
| Weekly | Clean the filter plate holes; dry and lightly oil the columns |
| Monthly | Check the four M12 nuts are still tight; check the clevis pin for play |
| Monthly | Confirm the interlock still stops the stroke when either button is released |
| As needed | Replace the filter plate when cleaning no longer restores drainage |

**The filter plate is the wear part.** It clogs and abrades faster than anything else,
which is why it is the cheapest item in the bill of materials to replace. Drawings are in
`cad/drawings/` — a machine shop can make a new one from steel offcut.

**Play in the clevis pin** means the pin has worn oval. Replace it. Running on a worn pin
turns a steady load into an impact load on every stroke.

## 7. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Piston does not move | Only one button making contact; supply off | Check both buttons, check the supply |
| Piston stops mid-stroke | A button released | Normal interlock behaviour — hold both |
| Water pools on top of the charge | Filter plate clogged | Clean the holes; replace the plate if it does not recover |
| Briquette crumbles on ejection | Charge too dry, dwell too short, or pressure too low | Try a wetter charge and a longer dwell — see section 8 |
| Briquette sticks in the mould | Cavity dirty or scored | Clean the bore; check for scoring |
| Briquette is wedge-shaped | Uneven charge, or piston running off-centre | Level the charge; if it persists, check concentricity |
| Piston rubs the bore | Misalignment | Stop. Do not force it. Check the frame and clevis pin |
| Rust on the columns | Left wet | Clean, dry, light oil |

## 8. Known limits

Be honest with yourself about what this machine is.

- **Briquette durability is not yet validated.** Published work on spent coffee grounds
  shows raw grounds failing durability tests without a binder. If your briquettes will not
  hold together, tapioca starch at about 7.5% by mass is the documented fallback.
- **Dwell time is unsettled.** 10 seconds is a starting point, not a result. The one
  coffee-waste study available used 180 seconds and produced better briquettes. If yours
  crumble, lengthen the dwell before you change anything else.
- **Throughput is low.** At 5–8 g per cycle this is a demonstrator. It cannot keep pace
  with the daily output of even a single café.
- **There is no drying stage.** Drying is on you, and it is the slow step.

---

Licensed under CERN-OHL-S-2.0. See [LICENSE](../LICENSE).
