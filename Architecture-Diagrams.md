This page documents the solution architecture for *Software Development Tycoon* using the C4 Model.
The diagrams included on this page follow the Context and Container levels of the C4 standard, providing a clear view of system scope, responsibilities, and interactions.

The diagrams are intended to help readers quickly understand:

* Who uses the system
* What is inside the system boundary
* How major parts of the system communicate
* Where responsibilities are separated

---

## Container Diagram Overview

The Container Diagram shows the internal structure of *Software Development Tycoon* at a high level.
It illustrates the major runtime components (containers), their responsibilities, and how they interact to support gameplay, sprint planning, SDLC modeling, and persistence.

This view focuses on **how the system is built**, rather than who uses it.

---
## Container Diagram:

<img width="821" height="931" alt="Container Diagram" src="https://github.com/user-attachments/assets/da32081a-ba87-4cbe-b95c-ed0a1d4cccaa" />

## Container Diagram Legend & Description

### Symbols

* **Person icon**

  * Represents a human user of the system.
  * In this diagram, the *Player* is the end user interacting with the game.

* **Rounded rectangles (boxes)**

  * Represent software containers (major executable components).
  * Each container has a clear responsibility and is implemented using Godot / GDScript or local storage.

* **Large dotted rectangle**

  * Represents the **system scope boundary**.
  * All containers inside this boundary are part of *Software Development Tycoon*.

* **Arrows**

  * Represent interactions or data flow between containers.
  * The arrow direction indicates which component initiates the interaction.

---

### Container Responsibilities

* **User Interface**

  * Displays project state, sprint planning screens, task assignments, and active events.
  * Serves as the main interaction point for the player.

* **Game & Sprint Controller**

  * Acts as the central coordinator for gameplay.
  * Controls sprint timing, game flow, and player-driven actions.

* **Task & Worker Manager**

  * Manages tasks, worker skills, workload distribution, and productivity calculations.
  * Applies player decisions to the simulated workforce.

* **Project SDLC Generator**

  * Models SDLC phases, project constraints, and quality attributes.
  * Provides structure and context for projects within the simulation.

* **Dynamic Event System**

  * Generates gameplay events such as bugs, requirement changes, and refactoring needs.
  * Introduces uncertainty and realism into sprint execution.
  * Events are influenced by the players actions and how well they chose workers for their task along with the current state of the project.

* **Persistence Layer**

  * Saves and loads game state, project progress, and worker data using local storage.
  * Ensures Save data is read and written in the proper format
---

### Key Interactions

* The **Player** interacts with the **User Interface** to make decisions.
* The **User Interface** sends player decisions to the **Game & Sprint Controller**.
* The **Game & Sprint Controller**:

  * Assigns work via the **Task & Worker Manager**
  * Generates or updates projects via the **Project SDLC Generator**
  * Responds to events from the **Dynamic Event System**
  * Reads from and writes to the **Persistence Layer**
* Updated game state is sent back to the **User Interface** for display.

---

## Context Diagram Overview

The Context Diagram provides a high-level view of *Software Development Tycoon* and its primary user.

This view answers the question: Who is the system for, and what does it do from the outside?

---
## Context Diagram:

<img width="280" height="471" alt="Context Diagram" src="https://github.com/user-attachments/assets/99b55251-5a8f-4c33-b7c5-97b7920c34bc" />

## Context Diagram Legend & Description

### Symbols

* **Person icon**

  * Represents a human role interacting with the system.
  * The *Player* is a software engineering student learning SDLC and project management concepts.

* **System box**

  * Represents the *Software Development Tycoon* game as a single black-box system.

* **Arrow**

  * Represents interaction between the user and the system.
  * The label describes the nature of that interaction.

---

### Context Description

* The **Player** uses *Software Development Tycoon* to:

  * Plan sprints
  * Assign workers to tasks
  * Respond to project and SDLC-related events
* The system simulates software development workflows to reinforce learning outcomes related to:

  * SDLC decision-making
  * Project constraints
  * Trade-offs between time, quality, and resources

---
