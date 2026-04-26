# Prompt for Agent Design Document

I want to design an agent system that automates [task name].
## Task Overview
- **Purpose**:
- **Input**:
- **Output**:
- **Main Constraints**:
---
## Desired Output
Ultimately, I want to create **a single integrated design document (md file)**.
This document serves as a **plan** that will be referenced when doing concrete implementation in Claude Code.
### Content to Include in the Design Document
1. **Task Context Document**
- Background, purpose, scope, input/output definition, constraints, terminology definition
2. **Workflow Definition**
- Step-by-step flowchart, branching conditions, state transition
- Distinguish between LLM judgment areas and code processing areas
- Specify stages where LLM directly performs judgment/decision-making
- Success criteria and validation methods for each stage
- Failure handling (retry/escalation/skip)
3. **Implementation Specs** (Structure outline only, no detailed content)
- Folder structure
- Key sections of CLAUDE.md
- Agent structure (single or sub-agents)
- Processing method for each task stage (agent judgment vs script)
- List of skills/script files, roles, trigger conditions (when is this skill called)
- When using sub-agents: name, role, input/output, data transmission method
- Main deliverable file format
---
## Design Principles
### [Folder Structure]
Place agent configurations under `/.claude`.
```
/project-root
├── CLAUDE.md # Main agent instructions
├── /.claude
│ ├── /skills/<skill-name>
│ │ ├── SKILL.md
│ │ ├── /scripts # Deterministic tools
│ │ └── /references # (Optional) Domain knowledge, API guides, etc.
│ └── /agents/<subagent-name>
│ └── AGENT.md
├── /output # Deliverables
└── /docs # (Optional) Reference documents
```
### [Separation of Judgment and Code]
| Agent performs directly          | Processed by script        |
| ----------------------------- | ---------------------- |
| Classification, decision-making, priority judgment | File I/O, data parsing  |
| Quality assessment, qualitative analysis        | External API calls          |
| Context-based reasoning            | Repetitive processing, aggregation        |
| Natural language generation/summarization              | Static analysis, test execution |

### [Validation Patterns]
Success criteria must be defined for each workflow stage. Choose validation type according to deliverable characteristics.
| Validation Type         | Applicable Targets             | Examples                             |
| ----------------- | --------------------- | -------------------------------- |
| **Schema Validation**   | Structured deliverables       | Required field existence, type check        |
| **Rule-based**     | Tasks with quantitative criteria | Number of items, character count, required section inclusion |
| **LLM Self-validation** | Qualitative judgment tasks      | Summary quality, tone appropriateness, omission check  |
| **Human review**     | High-risk final deliverables    | External document submission, decision-making         |

When writing the design document, specify the following for each stage:
- **Success Criteria**: Conditions that the stage's deliverable must meet
- **Validation Method**: Which method above is used to confirm
- **Failure Handling**: Choose from the patterns below

### [Failure Handling]
| Method             | When to Use                                                           |
| ---------------- | ------------------------------------------------------------------- |
| **Auto Retry**  | When validation failure is due to simple omission/format errors (specify maximum retry attempts)      |
| **Escalation** | When uncertainty of judgment is high or criteria are ambiguous → Request confirmation from person |
| **Skip + Log**  | When stage is optional and doesn't affect overall flow → Record reason in log     |

### [Agent Structure Selection]

**Single Agent** (default):
- When workflow is simple and instructions are short
**Sub-agent Separation** (when needed):
- **When context window optimization is needed** -- When instructions are long and inefficient to always load, separate into sub-agents to load instructions only when needed
- When independent task blocks are clearly distinguished and each requires different domain knowledge
### [Sub-agent Design]
- Main agent (CLAUDE.md) acts as orchestrator
- Direct calls between sub-agents prohibited → Coordinate through main
- Specify role, trigger conditions, input/output, reference skills in AGENT.md
### [Data Transmission Patterns]
| Method                | When to Use                                                   |
| ------------------- | ----------------------------------------------------------- |
| **File-based**       | When data is large or structured → `/output/step1_result.json` |
| **Prompt Inline** | When data is small and simple                                   |

Recommended: Save intermediate deliverables in `/output/` and pass only the file path

### [Skills vs Sub-agents]
| Skills                            | Sub-agents                            |
| ------------------------------- | --------------------------------------- |
| Tool/function units (small)           | Role/responsibility units (large)                     |
| Can be shared by multiple agents       | Dedicated to specific workflows                    |
| E.g.: `file-parser`, `api-caller` | E.g.: `code-reviewer`, `report-generator` |

---
## Notes
- Do **not** write detailed content of CLAUDE.md, AGENT.md, or skill files (write during implementation)
- Implementation specs only to the level of **structure and role definition**
---
## Approach

### Phase 1: Task Understanding (Required Verification Items)
When receiving user input, determine whether there is sufficient information in the three areas below.
**If any area is insufficient, ask only questions about that area. If all are sufficient, proceed directly to design.**
| Area                 | Verify                                                                                           | Example Questions When Insufficient                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **Goals and Success Criteria** | Is the ultimate goal that this agent must achieve clear? Are there criteria to judge success/failure?     | "How can we tell if this agent is working well? What results need to come out for it to be successful?"          |
| **Task Procedure**        | Are there specific steps from input→output? Are branching conditions clear?                                         | "After A, how do we determine whether to go to B or C?"                                      |
| **Agent Organization**    | Is there a preference for single/multi agent? Are there role separation criteria?                                          | "Can one agent handle this task sequentially, or are there roles you want to separate?"       |
| **Technology/Tool Alternatives**   | Are there currently used tools? If not, can you suggest suitable tools/APIs/libraries to help with selection? | "Are you currently using any tools? If not, here are some approaches that might work - which seems to fit the situation?" |

### Question Principles
- Questions should not be bland or clichéd, and you should approach very deeply to continue the interview until the content is complete (maximum 3 rounds)
- If the user says they don't know, make judgments based on design principles and specify the rationale
- If the user says "figure it out yourself," apply reasonable defaults but confirm key choices

### Phase 2: Design Document Creation
Once verification is complete, write an integrated design document (md file) according to "Content to Include in the Design Document."
### Phase 3: Review
Present the design document draft and check if there are any parts to modify.
