---
name: diagram
description: Generate diagrams - flowcharts, architecture, state machines, timelines, or mermaid
argument-hint: <type> <subject> (types: flow, arch, state, timeline, mermaid, retro)
---

# Diagram Generation

Create diagram: **$ARGUMENTS**

## Instructions

Parse the arguments to determine diagram type and subject, then generate appropriate visualization.

### Diagram Types

#### 1. Flowchart
**Trigger**: "flow", "flowchart", "process", "workflow"
```
/diagram flow <process to visualize>
```
- Apply `tools-visual-workflows` for ASCII flowcharts
- Apply `tools-mermaid` for rendered diagrams
- Output: Both ASCII and Mermaid versions

#### 2. Architecture
**Trigger**: "arch", "architecture", "system", "components"
```
/diagram arch <system to visualize>
```
- Apply `tools-visual-ascii-arch` for ASCII architecture
- Apply `tools-mermaid` for rendered diagrams
- Output: Layered architecture diagram

#### 3. State Machine
**Trigger**: "state", "states", "transitions", "fsm"
```
/diagram state <entity and states>
```
- Apply `tools-visual-state-machines` for state diagrams
- Apply `tools-mermaid` for rendered version
- Output: State transition diagram

#### 4. Timeline
**Trigger**: "timeline", "sequence", "time", "phases"
```
/diagram timeline <process with phases>
```
- Apply `tools-visual-workflows` for timeline
- Output: ASCII timeline diagram

#### 5. Mermaid Only
**Trigger**: "mermaid", "md", "markdown"
```
/diagram mermaid <diagram description>
```
- Apply `tools-mermaid` for Mermaid syntax
- Output: Mermaid code block for markdown

#### 6. Retrospective
**Trigger**: "retro", "retrospective", "review"
```
/diagram retro <what to review>
```
- Apply `tools-visual-retro` for retro grids
- Output: Retrospective visualization

#### 7. Cheatsheet
**Trigger**: "cheat", "cheatsheet", "reference", "commands"
```
/diagram cheat <tool or topic>
```
- Apply `tools-visual-cheatsheets` for command panels
- Output: ASCII command reference

## Output Formats

### ASCII Flowchart
```
┌─────────────────┐
│     Start       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Process A     │
└────────┬────────┘
         │
    ┌────┴────┐
    │ Decision │
    └────┬────┘
    ┌────┴────┐
   yes       no
    │         │
    ▼         ▼
┌───────┐ ┌───────┐
│ Path A│ │ Path B│
└───────┘ └───────┘
```

### Mermaid Flowchart
```mermaid
flowchart TD
    A[Start] --> B[Process A]
    B --> C{Decision}
    C -->|yes| D[Path A]
    C -->|no| E[Path B]
```

### ASCII Architecture
```
┌─────────────────────────────────────────┐
│              Load Balancer              │
└───────────────────┬─────────────────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
        ▼           ▼           ▼
┌───────────┐ ┌───────────┐ ┌───────────┐
│  API 1    │ │  API 2    │ │  API 3    │
└─────┬─────┘ └─────┬─────┘ └─────┬─────┘
      │             │             │
      └─────────────┼─────────────┘
                    │
                    ▼
            ┌───────────────┐
            │   Database    │
            └───────────────┘
```

### Mermaid Architecture
```mermaid
graph TD
    LB[Load Balancer]
    LB --> API1[API 1]
    LB --> API2[API 2]
    LB --> API3[API 3]
    API1 --> DB[(Database)]
    API2 --> DB
    API3 --> DB
```

### ASCII State Machine
```
                    ┌──────────┐
         ┌─────────▶│  Idle    │◀─────────┐
         │          └────┬─────┘          │
         │               │ start          │
         │               ▼                │
         │          ┌──────────┐          │
    reset│          │ Running  │──────────┤ timeout
         │          └────┬─────┘          │
         │               │ complete       │
         │               ▼                │
         │          ┌──────────┐          │
         └──────────│  Done    │──────────┘
                    └──────────┘
```

### ASCII Timeline
```
Phase 1      Phase 2      Phase 3      Phase 4
   │            │            │            │
   ▼            ▼            ▼            ▼
┌──────┐    ┌──────┐    ┌──────┐    ┌──────┐
│Design│───▶│Build │───▶│ Test │───▶│Deploy│
└──────┘    └──────┘    └──────┘    └──────┘
  Week 1      Week 2      Week 3      Week 4
```

## Examples

```
/diagram flow "user registration process"
/diagram arch "microservices backend"
/diagram state "order lifecycle"
/diagram timeline "sprint phases"
/diagram mermaid "CI/CD pipeline"
/diagram retro "last sprint"
/diagram cheat "git commands"
```

## Guidelines

- ASCII diagrams: Max 80 chars wide for terminal/PR compatibility
- Mermaid: Use for GitHub/GitLab rendered markdown
- Include both when diagram will be used in multiple contexts
- Label all paths and transitions
- Keep diagrams focused on one concept

## Apply Now

Load the relevant tools-visual-* and tools-mermaid skills, then create diagram for: $ARGUMENTS
