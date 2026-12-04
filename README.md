# ⌨️ Splited Core-Keyboard --- Custom Split Mechanical Keyboard

![Project Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![KiCad](https://img.shields.io/badge/PCB-KiCad-blue)
![Firmware](https://img.shields.io/badge/Firmware-QMK%20%2F%20ZMK-green)

Building a custom split mechanical keyboard completely from scratch! ⚡ Fueled by late-night tinkering and the awesome maker spirit at CoreDumped, this repo captures the whole thrilling journey: designing my very first PCB in KiCad, hand-soldering every component, crafting a 3D-printed case, and bringing the microcontroller to life!

---

## 📋 Table of Contents
1. [Project Status](#-project-status)
2. [PCB Design (KiCad)](#-pcb-design-kicad)
3. [Bill of Materials (BOM) & Costs](#-bill-of-materials-bom--costs)
4. [Soldering and Assembly](#-soldering-and-assembly)
5. [3D Case Design](#-3d-case-design)
6. [Microcontroller Programming (Firmware)](#-microcontroller-programming-firmware)
7. [Progress Gallery](#-progress-gallery)

---

## 🚀 Project Status

- [x] Schematic capture and PCB layout in KiCad
- [x] PCB manufacturing order placed and received
- [ ] Electronic components ordered and received (In progress)
- [ ] Soldering diodes, hotswap sockets, microcontrollers, and jacks
- [ ] 3D modeling and printing of the case and switch plates
- [ ] Firmware compilation and flashing
- [ ] Final testing and keymap tuning

---

## 🔌 PCB Design (KiCad)

The PCB was designed entirely in **KiCad**, starting from scratch and learning the fundamentals of mechanical keyboard circuit design (key matrix, anti-ghosting diodes, switch footprints, and inter-half communication).

* **Software used:** KiCad 10.0.8
* **Libraries used:** 
  * `[Main library name, e.g., marbastlib / scotokeebs / kbd]` — *(Add link to library repository)*
  * `[Additional library if applicable]`
* **Board features:**
  * Reversible / dedicated left-right design *(adjust according to your layout)*.
  * Compatible with `[MX / Choc / Hotswap]` switches.
  * Microcontroller: `[MCU name, e.g., Pro Micro / RP2040 / Nice!Nano]`.
  * Inter-half connection via `[TRRS / USB-C / Wireless]`.
* **Manufacturing:** The boards were ordered from `[Manufacturer name, e.g., JLCPCB / PCBWay]` and **have already been delivered**.

---

## 💰 Bill of Materials (BOM) & Costs

Below is the breakdown of all components required to complete both halves of the keyboard, including purchase links and expense tracking.

| Component | Qty | Link / Supplier | Status | Cost (€ / $) |
| :--- | :---: | :--- | :---: | :---: |
| **PCB Fabrication (x5 pcs)** | 1 batch | `[Link or manufacturer]` | ✅ Received | `0.00` |
| **Microcontrollers** (`[Model]`) | 2 | `[Purchase link]` | ⏳ Ordered | `0.00` |
| **1N4148 Diodes** (`[THT / SMD]`) | `[Qty]` | `[Purchase link]` | ⏳ Ordered | `0.00` |
| **Hotswap Sockets** | `[Qty]` | `[Purchase link]` | ⏳ Ordered | `0.00` |
| **TRRS Jacks / Connectors** | 2 | `[Purchase link]` | ⏳ Ordered | `0.00` |
| **TRRS Cable** | 1 | `[Purchase link]` | ⏳ Ordered | `0.00` |
| **Switches** (`[Model]`) | `[Qty]` | `[Purchase link]` | ⬜ Pending | `0.00` |
| **Keycaps** | 1 set | `[Purchase link]` | ⬜ Pending | `0.00` |
| **Screws / Standoffs (M2)** | `[Qty]` | `[Purchase link]` | ⬜ Pending | `0.00` |
| **3D Filament** (`[Material]`) | `[g / spool]` | `[Purchase link]` | ⬜ Pending | `0.00` |
| **Shipping & Taxes** | - | - | - | `0.00` |
| **TOTAL COST** | | | | **`0.00`** |

---

## 🛠️ Soldering and Assembly

*(Section reserved to document the soldering process once all components arrive).*

* **Planned soldering order:**
  1. Diodes (`1N4148`), ensuring correct polarity.
  2. Hotswap sockets and reset switches.
  3. TRRS jacks and microcontroller pin headers.
  4. Continuity testing with a multimeter before mounting switches.
* **Notes & troubleshooting:**
  * `[Add build notes here during assembly]`

---

## 🧊 3D Case Design

*(Section reserved to document CAD modeling and 3D printing).*

* **CAD Software used:** `[e.g., Fusion 360 / FreeCAD / Blender / OpenSCAD]`
* **Designed parts:**
  * [ ] Switch Plate
  * [ ] Bottom Case (with typing angle / tenting)
  * [ ] Microcontroller cover
* **3D Printing settings:**
  * **Material:** `[PLA / PETG / ABS]`
  * **Layer height:** `[e.g., 0.2 mm]`
  * **Infill:** `[e.g., 20%]`
* **Design notes:** `[Add details about tolerances, fitment, or design iterations]`

---

## 💻 Microcontroller Programming (Firmware)

*(Section reserved to document firmware setup and keymap configuration).*

* **Chosen firmware:** `[QMK / ZMK / KMK]`
* **Firmware repository / folder:** `[Link or path within this repo]`
* **Configured features:**
  * [ ] Row and column matrix pinout (`matrix_pins`)
  * [ ] Serial / I2C split communication between halves
  * [ ] Layer setup (*Base, Symbols, Numbers, Navigation*)
  * [ ] Home Row Mods / Combos / Tap Dance *(if applicable)*

---

## 📸 Progress Gallery

| KiCad PCB Layout | Delivered PCB | Assembly & Case |
| :---: | :---: | :---: |
| ![KiCad](path/to/kicad_image.png) | ![PCB](path/to/pcb_image.jpg) | *Coming soon* |
