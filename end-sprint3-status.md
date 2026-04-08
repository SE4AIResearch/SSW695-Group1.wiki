**Enhanced PC UI Contrast and Interaction Design**

Updated the PC interface to improve visual contrast, ensuring it clearly stands out from other on-screen elements and draws the user’s attention to key interactions. Interactive overlays, such as project selection, hiring, and upgrades, are designed to appear as distinct PC windows within the monitor view to create a more intuitive, realistic interaction model, allowing users to easily navigate between actions and return to the main screen.

**Standardized Character Visuals with Gray-Scale Textures**

Updated character textures by applying a gray-scale style to maintain visual consistency. This helps keep the user’s focus on key interactions and metrics while still representing team members in the environment.

**FONT SCALING**

Investigated inconsistencies in font scaling introduced by recent engine updates, focusing on how scaling behavior is affected beyond simple size adjustments. The approach prioritized refining and correcting the existing font configuration rather than replacing it, ensuring consistency across different UI elements and screen resolutions.

  *   **Implement Progressive Project Scaling**

Introduced a basic project difficulty scaling mechanism where complexity increases as the player completes more projects. Currently, this is implemented using a multiplier (1.025 per completed project) that gradually increases gameplay difficulty. Further refinement is needed to ensure this scaling aligns effectively with upgrades and other game mechanics, as the formula may evolve based on balancing requirements.

**Add Client-Based Project Constraints**

Introduced a set of client behavior constraints to add more realism and variability to project scenarios. These include clients who are confusing, nonchalant, savvy, business-oriented, and impatient, each influencing how requirements are communicated and how decisions affect project outcomes.

**Suite of Random Events Implemented**

Developed an initial set of random events integrated into the core gameplay system. Each event affects key metrics across frontend, backend, and documentation, etc., with outcomes dynamically determined by the user’s selections. Currently, five random events have been configured per project, establishing a foundation that can be expanded further in future iterations.

**Project Metrics Manipulation Implemented**

Implemented a dynamic project metrics system where metric values are directly influenced by gameplay actions. When a worker completes a task, the corresponding project metric is increased, with task completion speed varying based on the worker’s skill level. Additionally, user responses to random events now affect metrics. Correct decisions improve metrics, while incorrect choices decrease them, reinforcing the impact of user decisions on overall project performance.