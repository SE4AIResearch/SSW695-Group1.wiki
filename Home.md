# Welcome to the Software Development Tycoon​'s Wiki Page!

### Project Overview
1. Software projects often fail due to weak planning, poor management, resource misallocation, misapplied methodologies, and ineffective decision-making across the SDLC.
2. Students and early-career professionals lack hands-on experience applying project management concepts to real-world scenarios.
3. Software Development Tycoon is a simulation-based learning game that provides practical, experiential project management training.
4. Players make strategic decisions involving time, cost, scope, quality, risk, and team coordination in a realistic project environment.
5. The goal is to bridge the gap between theory and practice by improving SDLC understanding, decision-making, and project leadership readiness.


### Learning Goals/objectives
1. Provide users with a clear understanding of the different phases of SDLC and how they interrelate.
2. Enable users to evaluate and balance trade-offs between scope, time, cost, and quality.
3. Demonstrate how early planning and decision-making impacts the overall progress and outcome of the project.
4. Allows users to compare the effectiveness of different software development methodologies like Agile, Waterfall, Hybrid, etc.

### Project Scope 
1. Single-player simulation​ game focused on individual decision-making and learning.
2. High-level abstraction of software development projects​, focusing on management decisions rather than actual coding tasks.
3. One project managed at a time​ to maintain focused gameplay and simplified learning progression.
4. Sprint-based decision-making where the player makes planning, resource allocation, and risk management-related decisions in iterative cycles.
5. Performance evaluation based on cost, schedule, scope, quality, and stakeholders' satisfaction metrics.  

## Roles
- Project Lead: William: Provides overall leadership and strategic direction for the project.
- Project Manager: Joris: Leads planning, communications, and overall coordination.
- Tech Lead / Architect: William: Designs architecture, selects technology stack, ensures scalability.
- Frontend Developer: William: Implements UI and game logic integration.
- DevOps / Automation: Joris: Manages deployment, versioning, CI/CD workflows.
- Test Engineers: Joris, Priyanka: Develop and execute test plans, automate tests.
- UX Designers: Joris, Zhuo: Create wireframes, prototypes, and user flows.
- Requirements Engineers: Priyanka, Krish: Capture and validate gameplay and learning requirements.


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
    
    *   **Probability:** Medium
        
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

**Lightweight Backend Is Enough:** A minimal backend (or serverless approach) will be sufficient for persistence, scoring, and analytics without complex authentication or scaling needs.

**Limited Content Is Acceptable at Launch:** A small number of project types, events, and workers is acceptable for the initial version, with replayability driven by randomness rather than content volume.

**Players Are Motivated Learners:** The primary users (students and early-career professionals) are motivated to learn and tolerate some complexity in exchange for insight.

**Team Availability Is Consistent:** This project will consist of five team members assumed to be available throughout the semester-long timeline with predictable contribution levels.
