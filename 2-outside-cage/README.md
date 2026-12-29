# Outside cage

![Outside cage](picture.png)

A removable mesh cage around the lamp stops large insects before they enter. Openings are 6.35 mm (1/4 in). It drops over the crown, turns clockwise and settles over the six crown screw heads, so it needs no hardware of its own. The lid has to come off to remove it.

These are model results and estimates. **Nobody has printed or field tested this design yet.** Have someone qualified check it before you use it.

## Files

| File | What it is |
|---|---|
| `trap-outside-cage.3mf` | Every printed part except the lid, laid out for a 340 x 320 mm bed, with walls and infill set |
| `stl/` | Each printed part, already the right way up. No print settings |
| `trap-outside-cage.step` | The whole trap, lid included, for other CAD programs |
| `section.png` | The trap cut in half, without its lid |
| `source/` | The editable design, for the 3D Builds app in Claude |

The lid is in [`../lid`](../lid).

## Parts

**Print, in ASA (about 266 g, plus waste)**

| Part | File | Walls | Infill | Layer |
|---|---|---|---|---|
| Trap body | `stl/body.stl` | 4 | 100% | 0.2 mm |
| Crown | `stl/crown.stl` | 5 | 100% | 0.2 mm |
| Motor mount | `stl/motor_mount.stl` | 4 | 40% | 0.2 mm |
| Motor cap | `stl/motor_cap.stl` | 3 | 20% | 0.2 mm |
| Fan | `stl/fan.stl` | 3 | 100% | 0.12 mm |
| Lamp holder | `stl/lamp_holder.stl` | 4 | 100% | 0.2 mm |
| Lid adapter | `stl/adapter.stl` | 5 | 40% | 0.2 mm |
| Bycatch screen | `stl/screen.stl` | 3 | 100% | 0.2 mm |

**Buy**

| Part | Quantity |
|---|---|
| RF-500TB-12560 DC motor, 6 V, 2,700 rpm, 32 mm can, 2 mm shaft | 1 |
| BA9s LED lamp, 6.3 V AC/DC, warm white 2700K, replaces #44 and #47 | 1 |
| BA9s lamp socket with wire leads, 11 mm across, 19 mm long | 1 |
| 3 x 10 mm pan head screws for plastic, stainless | 15 |
| 1/4-20 x 1 in shoulder eye bolt, stainless | 1 |
| 1/4-20 nylon insert lock nut, stainless | 1 |
| 1/4 in washer, 1 in across, stainless with a rubber face | 1 |
| Closed cell foam tape, 3 mm thick, cut to a ring 32 mm outside and 24 mm inside | 1 |
| 22 AWG stranded wire, red and black, about 1 ft of each | 1 |
| 6 V battery lead, red and black, about 3 ft, to suit your battery | 1 |
| Inline fuse holder with a 1 A fuse | 1 |
| Adhesive lined heat shrink tubing | a few pieces |
| Zip ties, up to 2.5 mm wide | 3 |
| Standard CDC trap net, for a 3.5 in tube | 1 |

The lid needs a grommet and a copper tube too. See [`../lid`](../lid).

## Print settings

- **Material:** ASA for outdoor use. PETG is weaker in direct sun, and the strength estimates below are for ASA only.
- **Chamber:** enclosed and heated, about 45 to 60 °C. Let it cool slowly before you open the door.
- **Brim:** on the trap body and the crown.
- **Supports:** none needed.
- **Color:** white or light gray stays coolest in the sun.
- **Fumes:** ASA gives off styrene. Vent the printer outside or keep it out of rooms people use.
- The 3MF carries the walls, infill and layer height above. With the STL files, set them yourself.

**Before you print everything**

1. Measure your motor can (32 mm), lamp socket (11 mm across, for an 11.4 mm hole) and lid hole.
2. Print the fan first. It should push onto the 2 mm shaft by hand, firmly.
3. Slip one of your nets over a printed trap body.

## Assembly

You need calipers, a soldering iron, wire strippers, a heat gun, a screwdriver, scissors and a 6 V battery.

1. **Solder wires to the motor**
    - Cut one red and one black wire, 12 in long.
    - Solder one to each tab on the back of the motor. Either way round is fine for now.
    - Cover both joints with heat shrink.
2. **Drop the motor into its mount**
    - Shaft first, so it pokes out of the big hole.
    - The motor should sit flat on the cup's floor.
3. **Press the fan onto the shaft**
    - Rest the round bump on the back of the motor on the 1/4 in nut, flat side up, so the tabs carry no load.
    - Push the tall hub straight down onto the shaft.
    - Stop with a 1.5 mm gap between hub and mount, about two credit cards.
    - Spin it. It must not rub.
4. **Lay the foam ring on the motor**
    - Cut it from 3 mm foam tape: 32 mm outside, 24 mm inside.
    - Keep it off the solder tabs.
5. **Screw the motor cap on**
    - Lead both wires out through the notch.
    - Tighten the three screws a little at a time, just until the cap sits flat. Too tight strips the plastic.
6. **Tie the motor wires to the arm**
    - Find the arm with a small slot through it. That arm goes at the back.
    - Lay both wires along the top of it and zip tie them down through the slot.
    - Leave a little slack at the motor. Below the arm is the fan, so no wire may hang there.
7. **Lower the motor into the tube**
    - The net bead is the bottom of the tube. Go in from the top, fan first.
    - Line the three arms up with the lower holes, with the wired arm at the back, opposite the air arrow.
    - Leave the wires hanging out of the top.
8. **Screw the mount to the tube**
    - Start all three screws before you tighten any.
    - Spin the fan. It should clear the tube all the way round.
9. **Fit the socket in its holder**
    - Feed the leads up through the small hole in the holder.
    - Push the socket in from the open end until it stops at the ledge.
10. **Set the lamp holder in the crown**
    - It hangs through the middle hole, with its flange resting on top. The lid adapter traps it in the next steps.
    - Point its slot along the groove, toward the leg with the zip tie slot.
    - Lay the leads in the groove and down the small hole beside that leg.
    - Now close a zip tie in the holder's groove, under the crown, until the socket can't slide out. Trim the tail.
11. **Put the nut in the lid adapter**
    - Nylon collar facing out, toward you.
    - Push it to the bottom of the pocket. A bit of tape inside the pocket wall helps to hold it.
12. **Screw the lid adapter to the crown**
    - Check that no lead is pinched under the adapter.
    - The three screws go in from below, through the crown.
13. **Fit the lamp**
    - Push it up into the socket and turn it a little until it locks.
14. **Fit the crown on the tube**
    - Slide its three tongues inside the tube until the legs rest on the rim.
    - Put the leg with the zip tie slot at the back, over the motor wires.
    - Start all six screws, two in each leg, then tighten them a little at a time.
15. **Find which way round the wires go**
    - Battery unplugged, twist the three red wires together: battery, motor and lamp. Do the same with the three black.
    - Plug in briefly. Air must go down the tube, as the arrow shows, so a strip of tissue at the top is pulled in.
    - Air goes up: swap the two motor wires.
    - Lamp is dark: press it in again and check its joints, then swap the two lamp leads.
16. **Solder and seal the joints**
    - Unplug the battery and slide on the heat shrink first.
    - Solder each bundle of three, then shrink the tubing over it. Red and black must never touch.
    - The fuse goes in the red wire, near the battery plug.
17. **Tie the wires to the leg**
    - Pass a zip tie through the leg's slot and round the battery lead and both joints, so a tug on the lead never reaches the solder.
    - Leave about 4 in of slack in the motor wires, coiled up beside the leg and clear of the fan, so the crown can lift off. Keep them out of the tie.
    - Bring the lead out over the tube's rim, beside the leg.
    - Let it leave the trap downward, so rain runs off it and not into the joints.
18. **Put the CO2 tube in the lid**
    - The lid comes off the printer in one piece, with its colors already in it.
    - Squeeze the grommet into the small hole until the lid sits in its groove all round.
    - Smooth the cut ends of the 2 in copper tube, wet it and push it through, leaving about 20 mm above the lid.
    - Push your CO2 hose onto the top end when you hang the trap. Tie the hose up so its weight never pulls on the lid.
19. **Drop the bycatch screen on**
    - Do this before the lid goes on.
    - Line the narrow slot in its band up with the battery lead, then lower it over the crown and six screws.
    - Turn it clockwise, seen from above, until it stops and drops a little over the screw heads.
    - To take it off, unbolt the lid, lift slightly and turn it back.
    - If it won't turn, a crown screw isn't fully in.
20. **Bolt the lid on**
    - Turn it so the CO2 tube sits over a gap between two of the crown's legs.
    - Washer on top, rubber side down.
    - Turn the eye bolt into the captured nut by hand until the lid no longer turns. Pull up gently as it starts, so the nut is drawn up.
    - Go snug, not hard: it bears on plastic.
    - The 1 in bolt is only just long enough: look up from below and check that its tip reaches through the nut's nylon ring.
21. **Slip your net on and hang it**
    - Pull the net's sleeve up past the bead and close its band above it.
    - Hang the trap by the eye, plug in, and check the airflow once more.
    - Run a new trap overnight indoors before it goes in the field.
    - At each visit, brush leaves and insects off the screen. A blocked screen cuts the airflow.
    - When you put a screw back, turn it backward until it drops into its old thread, then tighten.

## Wiring

The motor and lamp are in parallel on one 6 V battery.

```
6 V battery (+) --- 1 A fuse ---+--- motor --------+
                                |                  |
                                +--- LED lamp ---+ |
                                                 | |
6 V battery (-) ---------------------------------+-+
```

- Put the fuse in the red wire, close to the battery plug. It is meant to limit the current if a wire shorts.
- Red and black must never touch. Seal every joint with heat shrink.
- Air must go down the tube, as the arrow shows. If it goes up, swap the two motor wires.
- Keep every wire above the fan, and unplug the battery before you reach into the tube.
- The motor is rated at 84 mA. Measure your lamp's current to work out the battery life.

## Not tested

- How the cage affects the mosquito catch or keeps out bycatch. Slim moths and small beetles can still pass a 6.35 mm opening.
- The airflow lost through the cage. A rough hand estimate is 10% when clean, and more as it clogs.
- The cage's fit was checked in the model at several points as it drops, turns and locks. Nobody has printed it. Its bars are 1.2 mm wide, so handle it gently.
- The motor mount, fan, lamp holder and lid adapter have not been strength tested.
- The strength estimates cover the tube and crown at a 100 N pull plus a 30 N knock on the lid, with a target factor of 3. Tube at its screw holes: 3.33. Crown at its screw holes: 4.44. Rest of the crown: 3.21. These margins are thin, and assume well bonded layers.
- Not covered by those estimates: the grip of the screws in plastic, repeated swinging in wind, sudden jolts and long sun exposure.
- Airflow. A rough estimate is about 2.5 m/s below the fan at 2,000 rpm, without a net or screen, and it could be off by a factor of two or more. It was made for a taller, 150 mm version of this tube. Compare it with a standard trap using an anemometer.
- The catch. Run it beside a standard CDC trap before you compare or pool counts.
- The wiring has not been built or tested. There is no switch or photocell, and no air gate, so insects may escape if the battery dies.
