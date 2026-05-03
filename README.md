# COA Visualizer — Computer Organization & Architecture Simulator

An interactive, single-file browser-based simulator that helps students and enthusiasts visualize and explore core concepts of Computer Organization and Architecture through animated, hands-on modules.

---

## 🚀 Live Demo

Open `CAO-Visualizer.html` directly in any modern web browser — no installation, no server, no dependencies required.

---

## ✨ Features

The simulator is organized into **18 modules** across three layers:

### 🔵 Layer 1 — Core
| # | Module | Description |
|---|--------|-------------|
| 01 | **Number Systems & Data Representation** | Live conversion between Decimal, Binary, Octal, and Hex; signed values, two's complement, and IEEE 754 32-bit floating-point breakdown |
| 02 | **Logic Gates & Boolean Algebra** | Simulate AND, OR, NOT, NAND, NOR, XOR, XNOR gates; generate truth tables; evaluate Boolean expressions |
| 03 | **CPU Register Organization** | Visualize PC, IR, MAR, MBR, AC, and general-purpose registers with animated data-flow |
| 04 | **Instruction Cycle Studio** | Step through Fetch → Decode → Execute with full micro-step animation and adjustable speed |
| 05 | **ALU Simulator** | Perform arithmetic, logical, and shift operations; observe flag register (Zero, Carry, Overflow, Sign) changes in real time |
| 06 | **Data Transfer & Bus System** | Explore how data moves across address, data, and control buses |
| 07 | **Memory Organization** | Inspect a visual memory map and understand address space layout |
| 08 | **Cache Memory Simulation** | Simulate cache hits/misses and view cache contents with performance metrics |

### 🟣 Layer 2 — Advanced
| # | Module | Description |
|---|--------|-------------|
| 09 | **Instruction Pipelining** | Visualize the 5-stage pipeline; observe pipeline hazards and a hazard log |
| 10 | **I/O & Interrupts** | Explore interrupt vector tables and I/O organization |
| 11 | **Bus Arbitration** | Understand bus arbitration schemes and priority resolution |
| 12 | **Control Unit Design** | Walk through micro-instruction sequences for hardwired vs. microprogrammed control |
| 13 | **Addressing Modes** | Interactive selector covering Immediate, Direct, Indirect, Register, and more, with worked examples |
| 14 | **Performance & Timing** | Analyze CPU performance metrics and timing diagrams |

### 🟢 Layer 3 — Interactive
| # | Module | Description |
|---|--------|-------------|
| 15 | **Assembly Instruction Sandbox** | Write and step through simple assembly instructions with live register updates |
| 16 | **Predictive Quiz System** | Test your COA knowledge with an adaptive quiz engine |
| 17 | **Manual Clock Mode** | Manually tick the clock cycle-by-cycle to observe state transitions |
| 18 | **Hardware Fault Simulator** | Inject faults and analyze the resulting fault log |

---

## 🖥️ Usage

1. **Clone or download** this repository.
2. Open `CAO-Visualizer.html` in a modern browser (Chrome, Firefox, Edge, Safari).
3. Use the left-hand navigation panel to switch between modules.
4. Interact with inputs, buttons, and sliders inside each module to run simulations.

```bash
git clone https://github.com/daksh151005/COA-Visualizer.git
cd COA-Visualizer
# Open in browser
open CAO-Visualizer.html        # macOS
xdg-open CAO-Visualizer.html   # Linux
start CAO-Visualizer.html       # Windows
```

---

## 🛠️ Tech Stack

| Technology | Role |
|-----------|------|
| HTML5 | Structure & layout |
| CSS3 (custom properties, animations) | Dark cyber-themed UI, glowing panels |
| Vanilla JavaScript | All simulation logic, animations, and interactivity |
| Google Fonts (Orbitron, Share Tech Mono, Exo 2) | Typography |

> **No frameworks, no build tools, no npm packages.** Everything runs in a single `.html` file.

---

## 📚 Topics Covered

- Number systems and data encodings (binary, hex, BCD, IEEE 754)
- Boolean algebra and logic gate design
- CPU internals: registers, ALU, control unit, instruction cycle
- Memory hierarchy: RAM, cache (direct-mapped, set-associative), addressing modes
- Pipelining, hazard detection, and performance analysis
- I/O organization and interrupt handling
- Bus architecture and arbitration protocols
- Assembly-level programming basics

---

## 🤝 Contributing

Contributions, bug reports, and feature suggestions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open source. Feel free to use it for educational purposes.

---

> Built with ❤️ to make Computer Organization & Architecture concepts visual and interactive.
