# Tool Use & Reflective Research Agent

A mini research agent that searches arXiv and the web with OpenAI tool calling, reflects on its own report, and publishes the result as HTML.

**Pipeline:** search → reflection → HTML

## What it covers
- Tool calling with OpenAI (`tool_choice="auto"`)
- Tools: arXiv search and Tavily web search
- Reflection: structured critique + rewrite
- Converting a report to styled HTML

## Structure
```
tool-use-research-agent/
├── tool_use_research_agent.ipynb
├── research_tools.py
├── requirements.txt
├── .env.example
└── README.md
```

## Setup
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # then add your API keys
jupyter notebook tool_use_research_agent.ipynb
```

## Environment variables
| Variable | Used for |
|----------|----------|
| `OPENAI_API_KEY` | OpenAI chat completions |
| `TAVILY_API_KEY` | Tavily web search |

## Notes
- Never commit your `.env` file.
- Tested with Python 3.11.
