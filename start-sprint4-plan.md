**Player earning Reward:**
1. Players earn a lump sum of money at the end of each project, based on overall performance across project metrics.
2. During each sprint, players receive a smaller incremental reward based on how effectively the sprint is managed.
3. A project difficulty variable is calculated using the combined values of frontend, backend, documentation, and other scalars.
4. This difficulty variable is used to determine per-sprint earnings, making more complex projects more rewarding.
5. Current earning formula: currency += (30 × projectDifficulty) + (5 × projectAmount) + (50 × teamRank).
6. Earnings per sprint are influenced by project difficulty, total number of projects completed, and team rank, encouraging consistent performance and progression.

**Enhanced User Feedback System:**
1. Visual feedback for each random event response to clearly indicate outcome quality.
2. Display a green checkmark for correct decisions, along with metric changes (e.g., +3 Documentation, +1 Frontend).
3. Display a yellow dash for neutral or “acceptable” responses with moderate impact.
4. A red 'X' for incorrect decisions, highlighting negative effects on project metrics.
This ensures feedback clearly communicates how user choices impact overall project performance.

**Random Event Trigger Mechanism**

Implemented a random event system where, at the end of each in-game week, a random value between 0 and 1 is generated and compared against a predefined event threshold. If the generated value is less than or equal to this threshold, a random event is triggered, prompting the phone to ring and notifying the player.

**Project Selection view:**

Updated the project selection view to display key attributes, including project name, client name, sprint count, and week count.

**4 keywords for each Methodology:**

Added 4 descriptive keywords to each software development methodology in the methodology selection screen. These keywords provide quick insights into the characteristics and approach of each methodology, helping users make more informed decisions when selecting a methodology for a project.




