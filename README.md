# 🧠 Multi-Agent Orchestrator

A multi-agent AI system where specialized agents collaborate to solve complex tasks. Built with LangGraph and CrewAI, enabling teams of AI agents (Researcher, Coder, Reviewer, Planner) to work together with shared context and coordinated reasoning.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi_Agent-purple)
![CrewAI](https://img.shields.io/badge/CrewAI-Orchestration-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 🏗️ Architecture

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
│     ┌──────▼─────┐ ┌─────▼──────┐ ┌────▼───────┐            │
│     │ Researcher │ │   Coder    │ │  Reviewer  │            │
│     │   Agent    │ │   Agent    │ │   Agent    │            │
│     │            │ │            │ │            │            │
│     │ • Search   │ │ • Generate │ │ • Analyze  │            │
│     │ • Analyze  │ │ • Refactor │ │ • Critique │            │
│     │ • Summarize│ │ • Test     │ │ • Approve  │            │
│     └────────────┘ └────────────┘ └────────────┘            │
│            │              │              │                      │
│            └──────────────┼──────────────┘                    │
│                           ▼                                    │
│                    ┌──────────────┐                            │
│                    │   Shared     │                            │
│                    │   Context    │                            │
│                    │   (State)    │                            │
│                    └──────────────┘                            │
│                                                                │
│  Patterns: Sequential │ Parallel │ Hierarchical │ Debate      │
└──────────────────────────────────────────────────────────────┘
```

---

## ✨ Features

- **Multi-Agent Collaboration** — Specialized agents working together on complex tasks
- **LangGraph State Machine** — Graph-based workflow with conditional routing
- **CrewAI Integration** — Role-based agent teams with delegation
- **4 Orchestration Patterns** — Sequential, Parallel, Hierarchical, Debate
- **Shared Context** — Agents share state and build on each other's work
- **Human-in-the-Loop** — Optional human approval at critical decision points
- **Tool Integration** — Each agent has specialized tools (search, code, review, etc.)
- **Streaming Output** — Real-time visibility into agent reasoning and actions
- **Extensible** — Easy to add new agent types and workflows

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/mkomera/multi-agent-orchestrator.git
cd multi-agent-orchestrator

# Install
pip install -r requirements.txt

# Configure
cp .env.example .env
# Add LLM API keys

# Run example
python examples/research_and_code.py
```

---

## 📁 Project Structure

```
multi-agent-orchestrator/
├── agents/
│   ├── base_agent.py           # Base agent class
│   ├── researcher.py           # Research & information gathering
│   ├── coder.py                # Code generation & refactoring
│   ├── reviewer.py             # Code/content review & critique
│   ├── planner.py              # Task decomposition & planning
│   ├── tester.py               # Test generation & validation
│   └── writer.py               # Documentation & content writing
├── orchestrator/
│   ├── langgraph_flow.py       # LangGraph state machine
│   ├── crewai_team.py          # CrewAI team configuration
│   ├── patterns/
│   │   ├── sequential.py       # A → B → C (pipeline)
│   │   ├── parallel.py         # A + B + C → Merge
│   │   ├── hierarchical.py     # Manager delegates to workers
│   │   └── debate.py           # Agents argue → consensus
│   ├── state.py                # Shared state management
│   └── router.py               # Conditional routing logic
├── tools/
│   ├── search_tool.py          # Web/document search
│   ├── code_tool.py            # Code execution sandbox
│   ├── file_tool.py            # File read/write operations
│   └── api_tool.py             # External API calls
├── examples/
│   ├── research_and_code.py    # Research topic → Generate code
│   ├── code_review_team.py     # Coder + Reviewer + Tester
│   ├── document_writer.py      # Research → Write → Review → Publish
│   └── debate_agents.py        # Two agents debate a technical decision
├── ui/
│   ├── streamlit_app.py        # Visual agent interaction
│   └── components/
├── tests/
├── requirements.txt
└── README.md
```

---

## 💡 Usage Examples

### Research → Code → Review Pipeline

```python
from orchestrator.langgraph_flow import MultiAgentFlow
from agents import Researcher, Coder, Reviewer

# Define the team
flow = MultiAgentFlow(
    agents=[Researcher(), Coder(), Reviewer()],
    pattern="sequential"
)

# Run the pipeline
result = flow.run("""
    Research best practices for implementing rate limiting in FastAPI,
    then generate a production-ready implementation,
    then review the code for security issues
""")

# Each agent contributes:
# 1. Researcher: Finds best practices, patterns, libraries
# 2. Coder: Generates implementation based on research
# 3. Reviewer: Reviews code, suggests improvements
print(result.final_output)
print(result.agent_contributions)
```

### Debate Pattern (Technical Decision)

```python
from orchestrator.patterns.debate import DebateOrchestrator

debate = DebateOrchestrator(
    agent_a=Agent(role="Advocate for PostgreSQL"),
    agent_b=Agent(role="Advocate for MongoDB"),
    judge=Agent(role="Technical Architect making final decision"),
    rounds=3
)

result = debate.run("Which database should we use for a real-time analytics system with 10M events/day?")

print(result.arguments_for)    # PostgreSQL arguments
print(result.arguments_against) # MongoDB arguments
print(result.decision)          # Judge's final decision with reasoning
```

### CrewAI Team

```python
from orchestrator.crewai_team import AgentTeam

team = AgentTeam(
    name="Feature Development",
    agents={
        "planner": {"role": "Break down feature into tasks", "tools": ["jira"]},
        "coder": {"role": "Implement the feature", "tools": ["code", "file"]},
        "tester": {"role": "Write and run tests", "tools": ["code", "test_runner"]},
        "reviewer": {"role": "Review code quality", "tools": ["code", "lint"]},
    },
    workflow="hierarchical",  # Planner delegates to others
    manager="planner"
)

result = team.execute("Implement a user authentication system with JWT tokens")
```

---

## 🔧 Orchestration Patterns

| Pattern | Use Case | How It Works |
|---------|----------|-------------|
| **Sequential** | Pipeline tasks (Research → Code → Review) | Agent A output → Agent B input → Agent C input |
| **Parallel** | Independent subtasks | All agents work simultaneously, results merged |
| **Hierarchical** | Complex projects | Manager agent delegates to specialist agents |
| **Debate** | Technical decisions | Agents argue positions, judge decides |

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| 2-Agent Sequential | 10-20s |
| 3-Agent Pipeline | 20-40s |
| Parallel (3 agents) | 8-15s |
| Debate (3 rounds) | 30-60s |
| Max Agents per Flow | 10+ |
| Supported LLMs | Bedrock, OpenAI, Azure, Local |

---

## 🔧 Configuration

```env
# LLM
LLM_PROVIDER=openai
LLM_MODEL=gpt-4
TEMPERATURE=0.7

# Agent Settings
MAX_ITERATIONS=10
HUMAN_IN_LOOP=false
STREAMING=true

# Tools
SEARCH_API_KEY=<access_key>
CODE_SANDBOX=docker
```

---

## 🤝 Contributing

Contributions welcome! Ideas:
- New agent types (Designer, DevOps, Data Analyst)
- Additional orchestration patterns
- Better state management strategies
- UI/visualization improvements

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
