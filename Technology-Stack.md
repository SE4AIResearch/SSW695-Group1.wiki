This page documents the technology stack for *Software Development Tycoon*.
It describes the tools, languages, frameworks, and infrastructure expected to be used to design, build, deploy, and evaluate the game over the course of the project.

This page is intended to help readers understand:

* What technologies are used at each layer of the system
* How development, deployment, and collaboration are supported
* Which tools are part of the **core MVP** versus **experimental or future extensions**
* Where flexibility exists for iteration without architectural redesign

---

## Core technology stack (MVP)

These technologies are expected to be used from the start of the project and form the foundation of the solution.

### Version control, documentation, and project management

* **GitHub**

  * **GitHub Wiki:** Central documentation hub (architecture, rules, design decisions)
  * **GitHub Projects:** Kanban-style board for sprint planning and task tracking
  * **Issues & Pull Requests:** Defect tracking, feature discussion, and code review
  * **Source Control:** Main repository hosting all game code, assets, and configs

* **Overleaf**

  * **LaTeX:** Documentation format used to create project paper. Will serve as a detailed extension of the GitHub Wiki
 
### Game engine and client runtime

* **Godot Engine (exact version TBD)**

  * Core game engine used to implement the simulation, UI, and gameplay loop
  * Supports rapid iteration and browser-based deployment via HTML5 export
* **Godot UI system (Control nodes, scenes, signals)**

  * Used to build dashboards, sprint planning screens, task assignment views, and event dialogs
  * Emphasizes clarity and cause-and-effect feedback for learning
* **GDScript**

  * Primary scripting language for gameplay logic, simulation rules, and systems
  * Chosen for tight integration with Godot and fast development velocity
* **Optional: C# (Godot Mono)**

  * May be explored for isolated systems if complexity or performance warrants it
  * Not required for MVP

### Hosting and deployment

* **Microsoft Azure (experimental)**

  * Used to host the web-exported game build
  * Provides a realistic cloud deployment environment with minimal setup
* **Alternative hosting options (not locked in)**

  * AWS or Google Cloud Platform may be evaluated if Azure proves unsuitable
* **Deployment model (experimental)**

  * Static web hosting for the game client
  * HTTPS by default

### Diagrams and visual modeling

* **Visual Paradigm / Microsoft Visio**

  * Used to create:

    * Context diagrams
    * Container diagrams
    * High-level architecture and data-flow views
  * Supports the C4-inspired documentation approach used throughout the wiki

---

## Supporting and analysis tooling

These tools support development, validation, and educational evaluation but are not part of the runtime game itself.

### Data analysis and experimentation

* **Python**

  * Used for:

    * Analyzing gameplay telemetry
    * Evaluating balance and probability tuning
    * Validating learning outcomes against design assumptions
  * May be used offline or in notebooks during playtesting and iteration

---

## Potential / experimental stack (post-MVP or stretch goals)

The following technologies are **not required for the MVP**, but may be explored if time and scope allow.

### AI-assisted simulation content

* **Python + Large Language Models (LLMs)**

  * Examples: ChatGPT, Gemini (exact provider TBD)
  * Potential uses:

    * Generating simulated project descriptions
    * Creating dynamic requirement changes or narrative event text
    * Increasing replayability without manual content creation
  * Guardrails:

    * Output remains abstract and deterministic where possible
    * AI augments content, not core gameplay logic

### Analytics and learning outcome measurement

* **Google Analytics (GA)**

  * Used to track anonymized gameplay metrics such as:

    * Methodology choices (Agile, Waterfall, Hybrid)
    * Project success/failure rates
    * Common player decision patterns
  * Purpose:

    * Assess whether gameplay outcomes align with intended learning objectives
    * Support tuning and instructor feedback
  * No personally identifiable information collected by default

---
