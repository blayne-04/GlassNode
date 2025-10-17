# GlassNode

> A transparent, Python-based desktop application for intuitive circuit design and step-by-step analysis.

---

## Description

GlassNode is an educational circuit simulation tool designed to demystify electrical engineering concepts. Unlike traditional "blackbox" solvers that simply provide an answer, this application takes a "glassbox" approach. Users can visually construct DC circuits and then see a detailed breakdown of the analysis, from applying Kirchhoff's Laws to more advanced techniques like Nodal Analysis and Thevenin's Theorem.

This project's core mission is to create a learning tool that not only calculates but also *teaches*.

## Features

### Core Functionality
* **Visual Schematic Editor:** Drag-and-drop interface for placing and connecting components.
* **Step-by-Step Solver:** Implements various analysis techniques and displays the mathematical setup (e.g., the `Ax = b` matrix) used to find the solution.
* **Equivalent Resistance Calculator:** Analyzes resistor networks to find the total equivalent resistance between two points.

### Implemented & Planned Techniques
- [ ] Kirchhoff's & Ohm's Law
- [ ] Nodal Analysis (Standard Case & Supernodes)
- [ ] Mesh Analysis (Standard Case & Supermeshes)
- [ ] Thevenin's Theorem
- [ ] Norton's Theorem

## Technology Stack

* **Backend & Solver:** Python 3
* **Numerical Computing:** NumPy
* **Graph Representation:** NetworkX
* **GUI Framework:** To be decided (e.g., PySide6, Kivy, Flet)

## Project Status

This project is in the initial development phase. The primary focus is on implementing the core solver engine before building the graphical user interface.

## Getting Started

### Prerequisites

* Python 3.8+
* `pip` and `venv`

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/](https://github.com/)[Your-GitHub-Username]/[Your-Repo-Name].git
    cd [Your-Repo-Name]
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    # For macOS/Linux
    python3 -m venv venv
    source venv/bin/activate

    # For Windows
    python -m venv venv
    venv\Scripts\activate
    ```

3.  **Install the required packages:**
    ```bash
    pip install numpy networkx
    ```

## Project Roadmap

1.  **Milestone 1: The Solver Core (MVP)**
    * Implement the `Circuit` class and Nodal Analysis logic.
    * Verify with unit tests for a simple voltage divider.
2.  **Milestone 2: The Visual Interface**
    * Select a GUI framework and build the component canvas.
3.  **Milestone 3: Integration & Core Features**
    * Connect the GUI to the solver backend and display results on the schematic.
4.  **Milestone 4: Advanced Solver Capabilities**
    * Implement Supernode and Mesh Analysis.
5.  **Milestone 5: Circuit Simplification Theorems**
    * Implement Thevenin/Norton equivalent calculators.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
