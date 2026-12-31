# Billy Bass hardware planning

The goal is a single fish that hears a person and speaks back in a funny voice. This phase covers physical assembly. Voice processing, calendar access and smart-home integration are outside this phase.

## Agreed requirements

- Billy should move his mouth in time with speech, turn his head and flap his tail. Whether these movements can overlap depends on the mechanism.
- Support both the original red button and a spoken wake word. Test speech pickup at distances up to 3 metres.
- Preserve the motion sensor for possible later use. Placement makes motion unreliable for triggering listening. Follow the [full conversion decision](adr/0001-full-conversion.md).
- Listen continuously during waking hours. Scheduled sleep may suspend wake-word detection. The red button must still wake Billy during sleep. Verify that the selected button input can wake the board from the chosen sleep mode.
- Aim for clear conversation at up to 3 metres. Test the original speaker first. Plan for eventual spoken interruption during playback, with microphone and speaker placement tested before permanent mounting.
- Fit the finished electronics inside the original enclosure. Preserve wall and tabletop use. Keep the front original. Prefer existing openings, with discreet rear or underside modifications allowed if needed.
- Prefer standard rechargeable cells in the original compartment if compatible and capable of three months between charges. Otherwise use a plug-in supply.
- Aim to spend under €30 on additional hardware. The firm ceiling is €50.
- Prototype on the two breadboards and test each subsystem separately. Transfer the verified circuit to soldered perfboard and secure it with a custom 3D-printed bracket.

## Controls and status

| Red button action | Behaviour |
| --- | --- |
| Tap while idle | Start listening |
| Tap during a reply | Interrupt playback |
| Tap during scheduled sleep | Wake Billy |
| Long press | Toggle microphone mute |

Use a concealed, low-power RGB indicator. Green means listening to a question, blue means processing, red means muted and amber means low battery. Include indicator usage in the power estimate.

## Conversation and power planning

Sleep from midnight to 08:00 local time. For the baseline estimate, assume all 20 daily interactions of 30 seconds occur during waking hours. Count each interaction once within the 16-hour waking window.

| State | Daily | 90-day example |
| --- | --- | --- |
| Waiting for the wake word | 15 h 50 min | 1,425 h |
| Interactions | 10 min | 15 h |
| Scheduled sleep | 8 h | 720 h |

### Battery feasibility

Plan for a plug-in low-voltage supply under the agreed three-month rule. The rear photo shows four AA slots marked 1.5 V. For a rechargeable example, four [Panasonic eneloop AA cells](https://www.panasonic.com/global/energy/products/eneloop/en/faq.html) at 1.2 V and 1.9 Ah each provide about 9.12 Wh in total before losses.

Even allocating all 9.12 Wh to the 1,425 hours waiting for a wake word leaves just 6.4 mW for the entire build during those hours. For comparison, [Espressif's Table 5-9](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf#page=67) lists 13.2 mA typical at 40 MHz with both cores idle in modem sleep and peripheral clocks disabled. At 3.3 V this is 43.6 mW, or about 62 Wh over those hours. This is a comparison point, not measured wake-word performance. It excludes the microphone, board overhead, conversations, movements and sleep.

Continuous listening on this ESP32 makes the battery target unrealistic with the original holder. Preserve the holder but leave it disconnected in the conversion. Do not feed the raw pack into the amplifier. Four 1.5 V cells in series would nominally supply 6 V, above the amplifier's 5.5 V operating limit. Confirm motor voltage, peak current and speaker rating before choosing an adapter or regulator. Plan a cable route clear of the stand and wall mounts.

### Movement

| State | Target movement |
| --- | --- |
| Idle | Rest flat against the plaque |
| Activated | Turn the head toward the speaker |
| Listening | Keep the head raised if the mechanism permits sustained use |
| Thinking | Make a brief movement if feasible |
| Speaking | Move the mouth in sync with speech |
| Occasional joke | Flap the tail when the mechanism permits |
| Finished | Return to rest |

Confirm how the head stays raised before planning prolonged motor operation. Check whether the head and tail share a motor.

## Parts and tools

The model numbers below come from the supplied photos and packaging. Items still awaiting identification are marked separately. No electrical tests have been performed.

| Part | Identification | Assembly implications |
| --- | --- | --- |
| Controller | [Waveshare ESP32-S3-DEV-KIT-N8R8](https://docs.waveshare.com/ESP32-S3-DEV-KIT-N8R8), SKU 24363, ESP32-S3-WROOM-1, 8 MB flash and 8 MB PSRAM | Bare board with USB-C and four loose strips. The generic NXRX print on the board covers multiple memory variants. The box identifies this one. |
| Microphone | [BerryBase GY-INMP441](https://www.berrybase.de/en/inmp441-mems-omnidirektionales-mikrofonmodul-i2s-interface), I²S digital audio | Plan for 3.3 V. Keep the sound opening clear. Confirm the pin labels and opening position before fitting the two small headers. |
| Amplifier | Purple [MAX98357A](https://www.analog.com/en/products/MAX98357A.html) I²S mono board, green terminal and installed seven-pin header | Back marked 2.5–5.5 V input, 4–8 Ω, 3 W, default 9 dB gain and mixed stereo output. Billy's speaker rating is still unknown. |
| Motor drivers | Ordered, awaiting delivery. Listed as Mini L298N, two channels, 2–10 V, 1.5 A | **Unverified.** The [seller title](https://www.roboter-bausatz.de/p/mini-motortreiber-l298n-2v-10v-1-5-a-2-kanal-pwm) alone cannot establish the chip, wiring or current limits. |
| Breadboards | Two reported. BerryBase BB-400P package shows 400 contacts, 83 × 55 mm, 2.54 mm spacing | Check access to both sides of the ESP32 before attaching headers. Leave the adhesive backing intact. |
| Jumper wires | Two identical [DUPK-40-FM-10](https://www.berrybase.de/en/product-datasheet/019234a374ad720fb0d72887fe58da44/create) packs, 80 male-to-female wires total, 10 cm each | Use for header-to-breadboard connections. No male-to-male links in these packs. Count any needed breadboard links after laying out the prototype. |
| Insulation | Assorted clear heat-shrink tubing and electrical tape | Available for final assembly. |
| Fish | Big Mouth Billy Bass, “He is back!” box, four AA slots, rear switch, folding stand and two wall slots | Exact revision, motor arrangement and speaker rating unknown. |

### Bench tools

- E641 LTGJB15 soldering iron, adjustable from 200 to 450 °C as reported. Spare tips and a metal stand are visible.
- Edi-Tronic 14218 lead-free solder, 0.5 mm, 10 g, 99.3% tin and 0.7% copper with 2% flux. Separate flux also reported.
- AstroAI AM33D manual-range multimeter per supplied product image. Match the physical meter's markings before giving dial settings.
- Helping hands, screwdrivers, pliers, wire stripper, cutters, USB data cable and 3D printer.

### Implications for the wiring plan

1. **Headers.** The controller has 22 holes along each edge. The photo shows four 20-pin strips. If they are breakaway strips, plan on one full strip plus a two-pin piece per edge. Check the fit and orientation without power before cutting or soldering.
2. **Indicator.** Try the onboard RGB LED on GPIO38 first. Check visibility through an existing opening when designing the bracket. Include the separate power LED and USB circuitry when measuring whole-board standby current. See the [Waveshare schematic](https://files.waveshare.com/upload/e/e1/ESP32-S3-DEV-KIT-N8R8-schematic.pdf).
3. **Pin selection.** Exclude GPIO35–37 because the module uses them for memory. Leave GPIO19/20 and GPIO43/44 free for USB and serial communication. See the [Espressif module datasheet, pin definitions](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf#page=12) and board schematic above.
4. **Speaker.** Both green terminal contacts are driven outputs. The speaker goes between them, with neither lead connected to ground or the old controller. See the [MAX98357A application circuit](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX98357A-MAX98357B.pdf#page=30).

## First internal inspection

1. Remove all batteries and unplug any external supply. Support the plaque edges on folded towels so the fish, fins and button carry no weight.
2. With the back facing up, locate six apparent case screws. Two sit beside the wall slots, one at each outer end and two below the battery area. Move the folding stand gently for access. Leave the recessed battery-cover fixing alone. Keep each screw in its original position on a paper sketch.
3. Lift the rear panel just a few millimetres. Stop if it resists or wires tighten. Support both halves close together without unplugging anything.
4. Take an overview showing both halves and wire routes. Add close-ups of the speaker markings, main board connectors, motor wires, button and sensor, and battery/switch wiring. Only photograph what is accessible. Include a ruler alongside any empty mounting space if convenient.
5. Leave connectors, gears and circuit boards in place. If closing the case, check for trapped wires before replacing screws.

Later, photograph both sides of the motor drivers on arrival and the actual microphone's pin labels and sound opening before soldering. No parts need to be purchased for the inspection.
