# Welcome to the Software Development Tycoon​'s Wiki Page!

### Project Overview
The Software Development Tycoon is a simulation game designed to show software engineering and project management concepts through an interactive decision-making game. The player assumes the role of a software project manager responsible for guiding a software project through a series of development sprints while managing constraints such as time, budget, team workload, and software quality.

Rather than focus on code implementation, this project emphasizes planning, coordination and tradeoff analysis. The system models the Software Development Life Cycle (SDLC) by allowing the player to make decisions related to requirements, design, implementation priorities, testing, documentation, and technical debt.

The simulator provides feedback on the consequences of the decisions made, allowing the user to explore how different strategies and methodologies influence project outcomes. The game is intended to be supplemental to traditional software engineering education by offering a safe, interactive environment for students.

### Project vision
The vision of the Software Engineering Tycoon game is to help bridge the gap between software engineering theory and real-world experience. This project aims to make concepts like SDLC phases, Agile practices, workload management and maintenance tradeoffs tangible by placing them in a simulation where decisions have visible and cumulative effects.
The simulator envisions a learning experience for students where they:
* Understand how SDLC phases interact
* Experience the impact of requirement changes, bugs, and resource constraints
* Learn that quality, documentation, and maintainability are outcomes of consistent decisions.

By placing the player in a managerial role, the game encourages risk assessment and long-term planning, which are essential skills in softwar engineering.

### Project Scope 
* Management of one software project at a time
* Sprint-based development structure
* Assignment of workers to tasks during each sprint
* Representation of workers with different skill sets
* Selection of development methodology, with different constraints and tradeoffs
* Simulation of SDLC-related variables such as: Quality, Schedule, Budget, Documentation quality, Error tracking maturity, Technical debt
* Dynamic project events (bugs, requirement changes, refactoring needs) that require player decisions
* Evaluation of project outcomes based on player decisions across sprints.

## Roles
- Project Manager: Krish
- Architect / Tech lead: William
- Developers: William
- DevOps / Automation: Joris
- Test Engineer: Joris, Priyanka
- UX Designer: Joris, Zhuo
- Requirements Engineer: Priyanka, Krish


## Project Risks
*   **Risk: Scope creep due to expanding SDLC features**
    
    *   **Probability:** High
        
    *   **Impact:** High
        
    *   **Mitigation:** Define a strict MVP focused on one complete gameplay loop and limit SDLC depth to essential mechanics only.
        
*   **Risk: Overly complex simulation logic reduces learning clarity**
    
    *   **Probability:** Medium
        
    *   **Impact:** High
        
    *   **Mitigation:** Keep decision rules simple and transparent; provide clear UI feedback showing cause-and-effect for player actions.
        
*   **Risk: Poor gameplay balance between methodologies (Agile, Waterfall, Hybrid)**
    
    *   **Probability:** Medium
        
    *   **Impact:** Medium
        
    *   **Mitigation:** Use adjustable configuration values and playtesting to tune probabilities and event frequency.
        
*   **Risk: Insufficient time for playtesting and iteration**
    
    *   **Probability:** High
        
    *   **Impact:** High
        
    *   **Mitigation:** Integrate early, conduct frequent internal playtests, and reserve final sprint exclusively for testing and tuning.
        
*   **Risk: UI/UX complexity overwhelms users**
    
    *   **Probability:** Medium
        
    *   **Impact:** Medium
        
    *   **Mitigation:** Use a simple dashboard layout and avoid presenting too many metrics at once.
        
*   **Risk: Team skill gaps across game design, UI, and backend development**
    
    *   **Probability:** Medium
        
    *   **Impact:** Medium
        
    *   **Mitigation:** Clearly assign ownership of components early and prioritize cross-training on critical systems.
        
*   **Risk: Deployment or hosting issues late in the project**
    
    *   **Probability:** Low
        
    *   **Impact:** High
        
    *   **Mitigation:** Deploy an early prototype and maintain a continuous deployment pipeline throughout development.
        
*   **Risk: Educational value does not meet instructor expectations**
    
    *   **Probability:** Medium
        
    *   **Impact:** Medium
        
    *   **Mitigation:** Align gameplay outcomes with explicit learning objectives and validate mechanics against SDLC theory.
        
*   **Risk: Event system feels repetitive or unfair**
    
    *   **Probability:** High
        
    *   **Impact:** Medium
        
    *   **Mitigation:** Use weighted randomness and cooldowns to ensure variety and prevent event spam.
## Assumptions 
**Single-Player Scope Is Maintained:** The project will remain strictly single-player with no multiplayer, competitive, or collaborative features introduced during development.

**High-Level Abstraction Is Acceptable:** The simulation intentionally avoids real coding, real tools, or enterprise-grade workflows. Stakeholders accept simplified representations of SDLC concepts.

**Core Gameplay Loop Is Prioritized Over Feature Breadth:** The project will focus on delivering one complete, polished gameplay loop rather than multiple partially implemented systems.

**Methodologies Modify Behavior, Not Architecture:** Waterfall, Agile, and Hybrid approaches affect probabilities, constraints, and event behavior—not entirely separate gameplay systems.

**Web-Based Deployment Is Sufficient:** The game will run in modern browsers without requiring native performance, real-time multiplayer, or advanced graphics.

**Lightweight Backend Is Enough:** A minimal backend (or serverless approach) will be sufficient for persistence, scoring, and analytics without complex authentication or scaling needs.

**Limited Content Is Acceptable at Launch:** A small number of project types, events, and workers is acceptable for the initial version, with replayability driven by randomness rather than content volume.

**Players Are Motivated Learners:** The primary users (students and early-career professionals) are motivated to learn and tolerate some complexity in exchange for insight.

**Team Availability Is Consistent:** This project will consist of five team members assumed to be available throughout the semster-long timeline with predictable contribution levels.
