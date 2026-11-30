# Agent Team

This project uses a **GitHub Copilot CLI-orchestrated agent team** running in a Codespace to build Mona's Project Pulse dashboard. The agents coordinate across research, planning, implementation, and design to deliver a polished, functional dashboard.

## Agents

### Orchestrator
- **Model:** Claude Opus 5.5 (copilot)
- **Definition:** `.github/agents/orchestrator.agent.md`
- **Responsibility:** Breaks down complex requests into tasks and coordinates the Planner, Coder, and Designer agents. Manages execution phases, verifies integration, and reports outcomes. Does not implement directly—focuses on delegation and coordination.

### Planner
- **Model:** Claude Opus 5.5 (copilot)
- **Definition:** `.github/agents/planner.agent.md`
- **Responsibility:** Researches the codebase, documentation, and dependencies to create detailed implementation plans. Identifies edge cases, dependencies, parallelizable work, and validation expectations. Provides structured plans the Orchestrator can turn into execution phases.

### Coder
- **Model:** GPT-5.5 (copilot)
- **Definition:** `.github/agents/coder.agent.md`
- **Responsibility:** Implements code-oriented tasks including Project Pulse app logic, bug fixes, and configuration. Follows repository patterns, keeps control flow simple, and validates changes before reporting. Handles runnable app setup including `.vscode/launch.json` and dashboard initialization.

### Designer
- **Model:** Gemini 3.7 Flash (copilot)
- **Definition:** `.github/agents/designer.agent.md`
- **Responsibility:** Creates UI/UX direction, visual design, and styling. Prioritizes usability, accessibility, and information hierarchy. Delivers a polished dashboard with visible project cards, status badges, responsive layout, and clear visual affordances rather than a bare HTML page.
