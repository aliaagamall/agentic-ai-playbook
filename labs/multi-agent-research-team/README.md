# Multi-Agent Research Team

A multi-agent workflow that plans, researches, writes, and edits a short research report.

```mermaid
flowchart TD
  T[Topic] --> P[Planner] --> E[Executor]
  E --> R[Research agent]
  E --> W[Writer agent]
  E --> D[Editor agent]
```

| Agent | Role | Model |
|---|---|---|
| Planner | Breaks the topic into steps | gpt-5-mini |
| Research | Searches arXiv, Tavily, and Wikipedia | gpt-4o |
| Writer | Drafts the content | gpt-4o |
| Editor | Reviews and improves drafts | gpt-4o |
| Executor | Routes each step to an agent | gpt-4o |

## Run

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add your API keys
jupyter notebook multi_agent_research_team.ipynb
```

Saved outputs are unedited model output. Verify citations before using them.

Based on the Agentic AI course by DeepLearning.AI.

## Certificate

[View my Agentic AI course certificate](https://coursera.org/share/f0b61265bed00ddb7d18df08ab5cb374)
