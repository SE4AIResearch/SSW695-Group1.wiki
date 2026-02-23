This page documents the User Interface (UI) structure for **Software Development Tycoon**.

The UI is designed to:

* Support a clear, decision-driven gameplay loop
* Reinforce SDLC learning objectives
* Provide structured navigation between gameplay systems
* Prevent information overload through modular screen separation

![Software Development Tycoon](https://github.com/user-attachments/assets/8b3b37d6-c6c9-44c9-a5f1-4ca1922f23d3)

# UI Design Principles

The interface is guided by the following principles:

### 1. Clarity Over Decoration

The UI uses a clean, structured layout that emphasizes information hierarchy over visual complexity.

### 2. Modular Screens

Each major gameplay function is separated into focused screens:

* Project Setup
* Sprint Allocation
* Metrics Tracking
* Kanban Board
* Event Resolution
* Team Management

### 3. Cause-and-Effect Visibility

All decisions made by the player affect measurable project metrics:

* Cost
* Schedule
* Scope
* Quality
* Stakeholder Satisfaction
* Team Member skills
* and more!

### 4. Progressive Disclosure

The UI avoids overwhelming the user by:

* Separating high-level dashboards from detailed views
* Using panels and overlays for specific actions
* Keeping one primary interaction per screen

---

# Primary UI Flow

The UI is organized into several high-level navigation states.


# Main Menu

The entry point of the game.

<img src="https://github.com/user-attachments/assets/5e0657e2-ad56-4f5b-83a6-a71bec9d5e5d" alt="SDT Main Menu" width="500" />

### Features:

* Start New Game
* Load Save
* Tutorial
* Learning Center
* Quit to Desktop

---

# Learning Center

The Learning Center supports the educational goals of the project.

<img src="https://github.com/user-attachments/assets/33232af5-8b17-417b-ae3b-fe435bab8665" alt="SDT Learning Center" width="500" />

### Topics Include:

* SDLC Overview
* Agile
* Waterfall
* Project Constraints (Time/Cost/Scope)
* Stakeholder Management
* Sprint Planning Basics
* Risk Management

Each topic includes:

* Definition
* Why It Matters
* How It Affects Gameplay

---

# Project Setup

The Project Setup flow introduces the scenario and defines constraints.

<img src="https://github.com/user-attachments/assets/a74288eb-5f0d-4c5d-b7f2-2b848e61eda9" alt="SDT Project Setup" width="500" />

### Components:

* Project Overview (client, budget, deadline, constraints)
* Methodology Selection (Agile, Waterfall, Hybrid)
* Sprint Initialization

---

# Central View (Core Gameplay Hub)

The Central View acts as the main gameplay dashboard.

<img src="https://github.com/user-attachments/assets/1c75db81-48c1-466a-8bc1-d6a8a2920867" alt="SDT Central View" width="500" />

It connects to:

* Worker Details
* Hiring
* Upgrades
* Sprint Allocations
* Trackable Metrics Panel
* Kanban Board
* Random Events
* Project Completion Summary

---

# Trackable Metrics Panel / Bar

A metrics component that displays:

* Cost
* Schedule
* Scope
* Quality
* Stakeholder Satisfaction

<img src="https://github.com/user-attachments/assets/d30532dc-99de-4305-86aa-762c59a14632" alt="SDT Trackable Metrics" width="500" />

### Purpose:

* Provides real-time performance feedback
* Reinforces trade-off learning
* Visualizes project health

---

# Sprint Allocations

Allows players to allocate resources during each sprint.

<img src="https://github.com/user-attachments/assets/011c8325-9a55-48f0-bb9c-2e55dc027a4f" alt="SDT Sprint Allocationsd" width="500" />

### Features:

* Assign team members
* Allocate workload
* Manage sprint focus
* Adjust scope or priorities

---

# Kanban / Sprint Progress View

Represents workflow state visually.

<img src="https://github.com/user-attachments/assets/2ac8e712-2baf-4135-9312-f94f0cde888c" alt="SDT Kanban Sprint Progress" width="500" />

### Features:

* Backlog
* In Progress
* Testing
* Done

---

# Worker Management System

<img src="https://github.com/user-attachments/assets/35d58123-4fa4-4b33-8262-f06afaa3bd34" alt="SDT Worker Management System" width="1000" />

## Worker Details Panel

Displays:

* Role
* Skill levels
* Traits
* Performance tendencies

## Hiring Screen

Allows player to:

* Compare candidates
* Evaluate skill trade-offs
* Expand team capacity

## Upgrades

Provides system-level improvements such as:

* Tool upgrades
* Automation improvements
* Productivity boosts

---

# Random Event System UI

Displays dynamic project events such as:

* New bugs discovered
* Stakeholder change requests
* Team member absence

<img src="https://github.com/user-attachments/assets/be6fc439-e223-419a-a80b-c2311b2628f1" alt="SDT Random Event System" width="500" />

Each event requires a decision:

* Accept / Reject
* Allocate resources
* Adjust schedule

---

# Pause & Settings

<img src="https://github.com/user-attachments/assets/58d61ad1-3cca-4f75-afa4-521f7b4e0f44" alt="SDT Pause Settings" width="500" />

The Pause Menu provides:

* Resume
* Settings
* Save
* Exit

The Settings Screen includes:

* Sound / Music
* Accessibility
* System options

---

# Project Completion Summary

<img src="https://github.com/user-attachments/assets/92d4760e-32c4-47ad-9ed4-564339d9bedb" alt="SDT Project Completion Summary" width="500" />

Displayed at project end.

Includes:

* Final metrics breakdown
* Score earned
* Currency earned
* Performance summary

This screen reinforces:

* Learning outcomes
* Decision consequences
* Reflection on trade-offs

---
