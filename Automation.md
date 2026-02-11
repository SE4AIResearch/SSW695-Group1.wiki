This page documents how *Software Development Tycoon* will use **automation** to reduce manual effort, improve consistency, and support a reliable development cadence across the 15-week project.

---

## Current automation (repo + project management)

We are using GitHub Projects built-in workflows to reduce overhead and keep the Kanban board accurate with minimal manual updates.

### GitHub Projects workflows (enabled)

Based on our current project workflow configuration, we will rely on the following automations:

* **Auto-add to project**

  * Newly created issues/PRs are automatically added to the Kanban board
* **Auto-add sub-issues to project**

  * Sub-issues inherit project tracking automatically
* **Item added to project / Item closed**

  * Project state updates automatically as items enter/leave the board
* **Pull request linked to issue**

  * Ensures traceability from implementation → requirement/task
* **Code review approved**

  * Can be used to trigger readiness states (e.g., “Ready to merge”)
* **Pull request merged / Auto-close issue**

  * Closes linked issues automatically after merge to reduce admin work

**Outcome:** the board reflects reality as work progresses, and we maintain a clean linkage between requirements → tasks → PRs.

---

## CI automation (builds + tests)

### Travis CI (planned primary CI)

We will use Travis CI to provide consistent CI behavior on every pull request and on merges to main.

**What Travis CI will automate**

* **Pull request validation**

  * Run formatting/lint checks (where available)
  * Run automated tests (unit tests for simulation logic)
  * Confirm the project builds successfully (at minimum: export/build step)
* **Main branch validation**

  * Build a release artifact (web export) whenever `main` is updated
  * Publish build artifacts for testers/instructors to access

**Why this matters**

* Reduces “works on my machine” issues
* Detects regressions early (especially important given playtesting + tuning constraints)
* Supports frequent internal playtests by keeping a “latest build” always available

---

## Deployment automation (web build delivery)

### Automated deploy pipeline (target behavior)

We want a simple “always playable” deployment flow:

* **On merge to `main`**

  * CI builds the **Godot Web (HTML5) export**
  * CI deploys it to the hosting target (Azure initially, alternatives possible)

Even if hosting details evolve, the automation intent stays the same:

* *One command / one pipeline* produces a playable build

---

## Possible automations 

### 1) Godot export + versioning automation

* Automatically stamp builds with:

  * Git commit hash
  * build timestamp
  * semantic version tag (e.g., `v0.4.0`)
* Store artifacts consistently (e.g., “latest” + “release history”)

### 2) Test strategy automation (minimal, high-value)

* **Unit tests** for:

  * event probability modifiers (Agile/Waterfall/Hybrid)
  * sprint outcome calculations
  * save/load migrations
* **Smoke tests** for the web build:

  * build launches
  * main menu loads
  * start game → plan sprint → end sprint does not crash

### 3) AI-assisted content generation automation

If the “Python + LLM” goal is adopted:

* A controlled script that generates project templates / narrative text
* Outputs committed as static content (not generated live during gameplay)
* Human review required before merging 

---