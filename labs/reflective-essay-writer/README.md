# Reflective Essay Writer

A small agentic workflow that uses the reflection pattern to improve an essay.

| Step | Function | Model |
|---|---|---|
| Draft | `generate_draft` | gpt-4o |
| Reflection | `reflect_on_draft` | gpt-5-mini |
| Revision | `revise_draft` | gpt-4o |

## Run

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # add your OpenAI API key
jupyter notebook reflective_essay_writer.ipynb
```

Based on the Agentic AI course by DeepLearning.AI.
