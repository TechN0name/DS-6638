# DS-6638 Clock 18650 Li-Ion Modification

<img src="./20261129_191418.jpg" alt="2026-11-29 19:14:18" width="600" />

Teardown and modification of a **DS-6638** digital clock to run on a rechargeable **18650 lithium-ion battery** with a **TP4056** charging and protection module, replacing the original three AAA batteries.

> **Photos:** All disassembly and wiring photos are located in the [`img/`](./img/) folder.

---

## Components Used
* **Clock:** DS-6638
* **Battery:** 18650 Li-ion cell (3.7V nominal)
* **Charging & Protection Module:** TP4056 (with DW01A + FS8205A protection circuit)

---

## Disassembly
1. Access the internals through the **front plastic panel**.
2. Remove the front plastic panel by applying medical **ethanol** alcohol and peeling it off gradually.
3. Peel the front panel off gradually to avoid cracking or bending the plastic.

<img src="./20261129_125602.jpg" alt="2026-11-29 12:56:02" width="600" />

<img src="./20261129_130248.jpg" alt="2026-11-29 13:02:48" width="600" />

---

## Wiring Notes
* **Common Ground (`-`):** The negative terminal on the 5V input connector and the clock's battery negative terminal share a common ground, so only a **single wire** is needed between them.
* **Positive Line (`+`):** On the TP4056 protection board, the `OUT+` and `B+` pads are internally connected. While a single wire can be used here, **two separate wires** were used in this build for easier routing and installation.

---

## ⚠️ Safety & Technical Note
* **Voltage Compatibility:** A fully charged 18650 cell reaches **4.2V** (3.7V nominal), which closely matches three fresh AAA batteries in series (~4.5V).
