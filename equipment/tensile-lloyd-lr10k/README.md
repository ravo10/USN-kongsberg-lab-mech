# Lloyd LR 10K – Universal Testing Machine

> **Norsk versjon:** [README.no.md](README.no.md) · **Quick card (A4, to laminate and keep at the machine):** [English](quick-card-en.pdf) · [Norsk](quick-card-no.pdf)

The Lloyd LR 10K (1990s, 10 kN) is used for tensile, compression and 3-point bending tests, for example in TSM2370 Lab 1 (axial tensile testing of aluminium with an optical extensometer).

*Norsk:* Lloyd LR 10K brukes til strekk-, trykk- og trepunkts bøyeprøving, blant annet i TSM2370 Lab 1. Les [den norske siden](README.no.md) for sikkerhet, testforløp og hurtigtaster på norsk.

The machine is run from a PC with the **LR 10K Control Software**, which has its own repository and documentation: [ravo10/lr10k-2027](https://github.com/ravo10/lr10k-2027). This page follows **version 2.1.0** (December 2026).

**Good to know in version 2.1.0:**

- The default test speed is **5 mm/min**. Before a test starts faster than that, *Start Test* asks first. For a trusted E-modulus, test slowly (the standards use about 1 mm/min): a warning above the graph appears if too few samples lie on the straight elastic part.
- The extensometer markers are now **50 mm apart** (was 60 mm), with version 2 of the placement guide. White or black markers work too, with the *White* and *Black* buttons.
- If the extensometer loses the markers, the test is paused once and a message asks: *End test* or *Keep paused*.

![Figure 1: The Lloyd LR 10K with numbered parts](images/01-lr10k-front.jpg)

*Figure 1. The Lloyd LR 10K with the camera extensometer. The numbers match the table.*

| No. | Part | What it does |
| --- | --- | --- |
| 1 | Load cell | Measures the force (up to 10 kN). |
| 2 | Crosshead | Moves up and down and pulls the specimen. |
| 3 | Upper grip | Holds the top of the specimen. |
| 4 | Lower grip | Holds the bottom of the specimen. |
| 5 | Camera (optical extensometer) | Films the two green markers on the specimen, on a 3D-printed holder. |
| 6 | **STOP button** | The machine's own emergency stop (red, on the base, right). Press it to stop everything. |

> **Note on the machine:** *"Machine shows about 2 % more load than is actually applied"* (Tinius Olsen service, 11 Mar 2022). Keep this in mind when you compare forces and strengths with literature values.

**Used in:** [TSM2370 Lab 1 – Axial tensile testing and strain measurement accuracy](../../labs/tsm2370-materialteknikk/README.md#lab-1--axial-tensile-testing-and-strain-measurement-accuracy)

## Where to find what

| You want to… | Read |
| --- | --- |
| Get an overview of the software and download it | [LR 10K Control Software – README](https://github.com/ravo10/lr10k-2027#readme) |
| Run a test step by step (setup, hotkeys, crucial points, saving, problems) | [User guide](https://github.com/ravo10/lr10k-2027/blob/main/docs/index.md) |
| Make and place the extensometer markers on the specimen | [Marker guide](https://github.com/ravo10/lr10k-2027/blob/main/docs/extensometer-markers.md) |
| Set up the webcam extensometer and its 3D-printed holder | [Suggested extensometer setup](https://github.com/ravo10/lr10k-2027/blob/main/docs/extensometer-setup.md) |
| Understand the Excel report | [User guide – Saving](https://github.com/ravo10/lr10k-2027/blob/main/docs/index.md#saving-a-successfully-completed-test--excel) |
| Get the whole test on one printable page (hotkeys, extensometer, safety) | Quick card: [English](quick-card-en.pdf) · [Norsk](quick-card-no.pdf) |
| Choose the test speed, extensometer or not, notched specimens | In the software: *Help* › *Test conditions*, and the [user guide](https://github.com/ravo10/lr10k-2027/blob/main/docs/index.md#after-completing-a-test) |
| See a complete example test (3D-printed PLA specimen, with photos, Excel and videos) | [Marker guide – example](https://github.com/ravo10/lr10k-2027/blob/main/docs/extensometer-markers.md#example-an-fdm-3d-printed-pla-specimen) |
| Practise without the machine | In the software: *GUI Settings* › *LR 10K Simulation* › *Activate* |

## Safety (short version)

- A tensile machine can crush fingers and break specimens violently. Keep hands out of the grips while the crosshead moves.
- Keep the machine's own **STOP button** (red, on the base, right, no. 6 in Figure 1) within reach during every test.
- Check the results before you rely on them. The software is a USN student/community project, not made or supported by Lloyd Instruments or AMETEK.

The full safety section is in the [software README](https://github.com/ravo10/lr10k-2027#safety).

<!-- TODO: a machine guide in the same style as the MXT50 guide (labelled photos of the grips, load cell, crosshead controls, extensometer placement) can be added here as README.md / README.no.md. -->
