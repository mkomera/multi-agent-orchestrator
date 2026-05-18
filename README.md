# Multi-Agent Orchestrator

A multi-agent AI system where specialized agents collaborate to solve complex tasks. Built with LangGraph and CrewAI, enabling teams of AI agents (Researcher, Coder, Reviewer, Planner) to work together with shared context and coordinated reasoning.

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                  Multi-Agent Orchestrator                       │
├──────────────────────────────────────────────────────────────┤
│                                                                │
│                    ┌──────────────┐                            │
│                    │  Orchestrator │                            │
│                    │  (LangGraph)  │                            │
│                    └──────┬───────┘                            │
│                           │                                    │
│            ┌──────────────┼──────────────┐                    │
│            │              │              │                      │
│     ┌──────v─────┐ ┌─────v──────┐ ┌────v───────┐            │
│     │ Researcher │ │   Coder    │ │  Reviewer  │            │
│     │   Agent    │ │   Agent    │ │   Agent    │            │
│     │            │ │            │ │            │            │
│     │  Search    │ │  Generate  │ │  Analyze   │            │
│     │  Analyze   │ │  Refactor  │ │  Critique  │            │
│     │  Summarize │ │  Test      │ │  Approve   │            │
│     └────────────┘ └────────────┘ └────────────┘            │
│            │              │              │                      │
│            └──────────────┼──────────────┘                    │
│                           v                                    │
│                    ┌──────────────┐                            │
│                    │   Shared     │                            │
│                    │   Context    │                            │
│                    └──────────────┘                            │
│                                                                │
│  Patterns: Sequential | Parallel | Hierarchical | Debate      │
└──────────────────────────────────────────────────────────────┘
```

---

## Features

- Multi-agent collaboration — specialized agents working together on complex tasks
- LangGraph state machine — graph-based workflow with conditional routing
- CrewAI integration — role-based agent teams with delegation
- 4 orchestration patterns — Sequential, Parallel, Hierarchical, Debate
- Shared context — agents share state and build on each other's work
- Human-in-the-loop — optional human approval at critical decision points
- Tool integration — each agent has specialized tools
- Streaming output — real-time visibility into agent reasoning
- Extensible — easy to add new agent types and workflows

---

## Quick Start

```bash
git clone https://github.com/mkomera/multi-agent-orchestrator.git
cd multi-agent-orchestrator

pip install -r requirements.txt

cp .env.example .env

python examples/research_and_code.py
```

---

## Project Structure

```
multi-agent-orchestrator/
├── agents/
│   ├── base_agent.py           # Base agent class
│   ├── researcher.py           # Research and information gathering
│   ├── coder.py                # Code generation and refactoring
│   ├── reviewer.py             # Code/content review and critique
│   ├── planner.py              # Task decomposition and planning
│   └── tester.py               # Test generation and validation
├── orchestrator/
│   ├── langgraph_flow.py       # LangGraph state machine
│   ├── crewai_team.py          # CrewAI team configuration
│   ├── patterns/
│   │   ├── sequential.py       # A then B then C
│   │   ├── parallel.py         # A + B + C then merge
│   │   ├── hierarchical.py     # Manager delegates to workers
│   │   └── debate.py           # Agents argue, judge decides
│   ├── state.py                # Shared state management
│   └── router.py               # Conditional routing logic
├── tools/
│   ├── search_tool.py
│   ├── code_tool.py
│   └── file_tool.py
├── examples/
│   ├── research_and_code.py
│   ├── code_review_team.py
│   └── debate_agents.py
├── tests/
├── requirements.txt
└── README.md
```

---

## Usage

### Sequential Pipeline

```python
from orchestrator.langgraph_flow import MultiAgentFlow
from agents import Researcher, Coder, Reviewer

flow = MultiAgentFlow(
    agents=[Researcher(), Coder(), Reviewer()],
    pattern="sequential"
)

result = flow.run("""
    Research best practices for rate limiting in FastAPI,
    then generate a production-ready implementation,
    then review the code for security issues
""")

print(result.final_output)
print(result.agent_contributions)
```

### Debate Pattern

```python
from orchestrator.patterns.debate import DebateOrchestrator

debate = DebateOrchestrator(
    agent_a=Agent(role="Advocate for PostgreSQL"),
    agent_b=Agent(role="Advocate for MongoDB"),
    judge=Agent(role="Technical Architect"),
    rounds=3
)

result = debate.run("Which database for a real-time analytics system with 10M events/day?")
print(result.decision)
```

---

## Orchestration Patterns

| Pattern | Use Case | How It Works |
|---------|----------|-------------|
| Sequential | Pipeline tasks | Agent A output feeds Agent B input feeds Agent C |
| Parallel | Independent subtasks | All agents work simultaneously, results merged |
| Hierarchical | Complex projects | Manager delegates to specialist agents |
| Debate | Technical decisions | Agents argue positions, judge decides |

---

## License

MIT
