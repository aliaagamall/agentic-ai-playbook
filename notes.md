# Agentic AI Notes

Based on the Agentic AI course by DeepLearning.AI (Andrew Ng).

## Contents
1. [What Is Agentic AI](#1-what-is-agentic-ai)
2. [Degrees of Autonomy](#2-degrees-of-autonomy)
3. [Benefits](#3-benefits)
4. [Applications and Difficulty](#4-applications-and-difficulty)
5. [Task Decomposition](#5-task-decomposition)
6. [Building Blocks](#6-building-blocks)
7. [Design Patterns](#7-design-patterns)
8. [Reflection](#8-reflection)
9. [Tool Use](#9-tool-use)
10. [Planning](#10-planning)
11. [Multi-Agent Systems](#11-multi-agent-systems)
12. [Example Project: Research Agent](#12-example-project-research-agent)
13. [Evaluation (Evals)](#13-evaluation-evals)
14. [Error Analysis and Prioritizing Next Steps](#14-error-analysis-and-prioritizing-next-steps)
15. [Component-Level Evals](#15-component-level-evals)
16. [Improving Components](#16-improving-components)
17. [Latency and Cost Optimization](#17-latency-and-cost-optimization)
18. [Development Process Summary](#18-development-process-summary)
19. [Conclusion](#19-conclusion)
20. [Environment Setup](#20-environment-setup)
21. [Resources](#21-resources)

---

## 1. What Is Agentic AI

### Background (Andrew Ng)
- He coined the term **agentic** for an important, fast-growing trend in building LLM-based apps.
- Marketers then applied the label to almost everything, so hype skyrocketed.
- Truly useful agentic applications have also grown very rapidly, though not as fast as the hype.
- Many of his teams' projects would be impossible without agentic workflows.
- Building them is one of the most important and valuable skills in AI today (job opportunities, building software).
- Key skills: task decomposition, building each step well (tricky but important), and a disciplined process of evals and error analysis, one of the biggest differences between highly effective and less effective builders.

**Definition:** An agentic AI workflow is a process where an LLM-based app executes **multiple steps** to complete a task.

### Direct generation vs agentic workflow
| Aspect | Non-agentic (direct) | Agentic |
|---|---|---|
| Process | One prompt, one output | Multiple iterative steps |
| Analogy | Typing an essay first word to last, never using backspace | Think, research, draft, revise, think again |
| Quality | Surprisingly good despite the constraint, but may stay surface-level / obvious | Much better work product |
| Time | Faster | Takes longer |

- Neither people nor AI models do their best writing in a strictly linear single pass.

**Non-agentic**

```mermaid
flowchart TD
  P[Prompt] --> L[LLM] --> E[Essay]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class P input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class L llm
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class E output
```

**Agentic**

```mermaid
flowchart TD
  T[Topic] --> O[Outline] --> N[Search needed?] --> S[Search terms] --> W[Web search API]
  W --> F[Fetch pages] --> D1[First draft] --> R[Reflect] --> V[Revise]
  V -->|loop, more research if needed| R
  V --> H[Optional human-in-the-loop: review key facts] --> V2[Revise] --> FIN[Final]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class T input
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class FIN output
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class O,D1,R,V,H,V2 step
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class N,S,W,F tool
```

- Human in the loop is a design choice: the LLM gets the option to request human review.

### Prompting terms
| Term | Examples of desired input-output pairs in the prompt |
|---|---|
| Zero-shot | 0 |
| One-shot | 1 |
| Two-shot / few-shot | 2 or a few |

- Direct generation is also called "zero-shot prompting" when no examples are included.

### Current uses
- Customer support agents.
- Deep research and insightful research reports.
- Processing tricky legal documents.
- Reviewing patient input and suggesting possible medical diagnoses.

---

## 2. Degrees of Autonomy

### Why "agentic" (adjective) instead of "agent" (binary)
- A growing debate asked what counts as a "true agent"; Ng considered it unnecessary.
- As an adjective, systems can be agentic **to different degrees**, so the focus moves to building.
- A team member objected to inventing another word; Ng used it anyway, then wrote about it in The Batch newsletter and on social media. He thinks this helped move past the debate.

### Spectrum
```mermaid
flowchart TD
  A["Less autonomous<br/>Steps fixed by programmer"] <--> B["Semi-autonomous<br/>LLM makes some decisions"] <--> C["Highly autonomous<br/>LLM decides the steps, may create tools"]
  style A fill:#dcf5dc,stroke:#43a047,color:#1f2937
  style B fill:#fff3c4,stroke:#e0a800,color:#1f2937
  style C fill:#ffe0e0,stroke:#d9534f,color:#1f2937
```

| Aspect | Less autonomous | Semi-autonomous | Highly autonomous |
|---|---|---|---|
| Step sequence | Predetermined, deterministic | In between | Decided by the LLM |
| Tools | Calls hard-coded by engineer | LLM chooses, from mostly predefined tools (see [Tool Use](#9-tool-use)) | LLM decides; may write new functions/tools and execute them |
| Where autonomy lies | Mostly in the generated text | Some decisions | Many decisions |
| Control | More controllable | In between | Less controllable, more unpredictable |
| Maturity | Very valuable, widely used in businesses today | - | Being worked on; active research |

- The research agent in section 12 is a relatively complex, highly autonomous example.

### Example: essay about black holes
Course diagram color notation:

| Color | Meaning |
|---|---|
| Red | User input (query or input document) |
| Gray | LLM call |
| Green | Other software performing an action (web search API, code fetching a page) |

**Less autonomous**

```mermaid
flowchart TD
  Q1[/Query/] --> A1[LLM: search queries] --> A2{{Web search}} --> A3{{Web fetch}} --> A4[LLM: write essay]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class Q1 input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class A1,A4 llm
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class A2,A3 tool
```

**More autonomous**

```mermaid
flowchart TD
  Q2[/Query/] --> B1["LLM chooses: web search, news search, arXiv papers"]
  B1 --> B2["LLM decides: how many pages? convert PDF to text?"]
  B2 --> B3{{Fetch}} --> B4[LLM: write] --> B5[LLM: reflect / improve?]
  B5 -->|fetch more pages| B3
  B5 --> B6[Output]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class Q2 input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class B1,B2,B4,B5 llm
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class B3 tool
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class B6 output
```

- The less autonomous version works okay.

---

## 3. Benefits

| Benefit | Meaning |
|---|---|
| Performance (main reason) | Much better results; makes many previously impossible tasks possible |
| Parallelism | Runs some steps simultaneously |
| Modularity | Combine the best components from many places; add or swap them |

### Performance: HumanEval coding benchmark (pass@k metric)
| Model | Direct code writing | With agentic workflow (e.g. write, reflect, improve) |
|---|---|---|
| GPT-3.5 (basis of first public ChatGPT) | 40% | Much higher |
| GPT-4 | 67% | Also much better |

- The GPT-3.5 to GPT-4 jump is huge, yet **smaller** than the gain from wrapping GPT-3.5 in an agentic workflow.
- Even today's best LLMs perform much better inside an agentic workflow.

### Parallelism
```mermaid
flowchart TD
  T[Essay topic] --> L1[LLM 1: search terms] --> S1[Search] --> P1[3 pages]
  T --> L2[LLM 2: search terms] --> S2[Search] --> P2[3 pages]
  T --> L3[LLM 3: search terms] --> S3[Search] --> P3[3 pages]
  P1 --> E[LLM: essay]
  P2 --> E
  P3 --> E
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class T input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class L1,L2,L3,E llm
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class S1,S2,S3 tool
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class P1,P2,P3 step
```
- A human would read the 9 pages one at a time.
- Slower than single-prompt generation, but can be much faster than a human doing the same task.
- Parallelism is also a latency optimization (see [section 17](#17-latency-and-cost-optimization)).

### Modularity
| What to swap or add | Options |
|---|---|
| Web search engine | Google (e.g. via Serper), Bing, DuckDuckGo, Tavily, You.com; many are designed for LLM use |
| Search type | News search, e.g. latest black hole breakthroughs |
| LLM / provider | Different model per step, keeping whichever performs best |

- Which option is best is measured with component-level evals (see [section 15](#15-component-level-evals)).

---

## 4. Applications and Difficulty

### Invoice processing (clear process, easier)
Goal: record who to pay and by when, so payment is issued on time (often done manually in finance departments).

| Field | Example value |
|---|---|
| Biller | TechFlow Solutions |
| Biller address | (extracted from invoice) |
| Amount due | $3,000 |
| Due date | August 20, 2025 |

```mermaid
flowchart TD
  A[PDF invoice] --> B["PDF-to-text API (e.g. Markdown)"] --> C{LLM: is it an invoice?}
  C -->|No| D[Ignore]
  C -->|Yes| E[Extract fields] --> F[Tool: update database]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class B tool
  classDef check fill:#fff3c4,stroke:#e0a800,color:#1f2937
  class C check
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class D,F output
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class E step
```

### Basic customer order inquiries (clear process, slightly harder)
```mermaid
flowchart TD
  A[Customer email] --> B["LLM: verify it is about an order;<br/>extract name, order details, order number"]
  B --> C["LLM calls orders database<br/>(customer/order and shipping records)"]
  C --> D[LLM drafts reply] --> E["'Request review' tool"] --> F[Human review queue] -->|approved| G[Send]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class B,C,D llm
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class E tool
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class F step
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class G output
```
- Built and deployed in many businesses today.
- Alternative design: LLM sends the reply itself through an email API.

### General customer service (steps unknown in advance, harder)
| Customer request | Steps the agent must plan |
|---|---|
| "Do you have black jeans or blue jeans?" | Check black inventory -> check blue inventory -> reply |
| "I'd like to return the beach towel I bought" | Verify purchase -> check policy (e.g. within 30 days and unused) -> if allowed: issue return packing slip and set record to "return pending" |

- The app must decide the required steps itself. Recent approaches exist for this.

### Computer use (especially difficult)
- Agent uses a web browser: reads pages, reasons over content, clicks, fills text fields, decides the next action.
- Demo task: check seat availability on two specific United flights from San Francisco to Washington DC (DCA).

```mermaid
flowchart TD
  A[United site] -->|trouble checking| B[Google Flights] --> C[Find matching options] --> D[Pick one] --> E["Back to United (correct page)"] --> F[Seats available]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class B,C,D,E step
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class F output
```

- Exciting, cutting-edge research; many companies are working on it.
- Limits: slow-loading pages can confuse agents; many pages are still too hard to parse accurately.
- Not yet reliable enough for mission-critical use.

### What makes a task easier or harder
| Easier | Harder |
|---|---|
| Clear step-by-step process or existing SOP (codifying it can still be a lot of work) | Steps not known ahead; agent must plan/solve as it goes |
| Text-only inputs (LLMs grew up on text) | Multimodal inputs (vision, audio) |
| More reliable | More unpredictable, less reliable |

---

## 5. Task Decomposition

**Goal:** turn work that people and businesses do into discrete steps.

### Method
```mermaid
flowchart TD
  A[Look at how a human would do the task] --> B[Split into steps]
  B --> C{"Can an LLM, short code, function call<br/>or tool do each step?"}
  C -->|No| D[How would a human do it? Decompose further] --> C
  C -->|Yes| E[Implement] --> F[Build] --> G[Examine results] --> H[Evaluate] --> I{Good enough?}
  I -->|No, iterate| F
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class B,D,E,F,G,H step
  classDef check fill:#fff3c4,stroke:#e0a800,color:#1f2937
  class C,I check
```

### Example 1: research essay (progressive refinement)
| Version | Steps | Problem |
|---|---|---|
| V1 | Direct generation | Surface-level, obvious facts, not deep enough |
| V2 | Outline -> search terms + web search -> write from results | Deeper, but may feel disjointed (start, middle, end inconsistent) |
| V3 | Outline -> search -> first draft -> identify needed revisions -> revise | Richer process; modify further if needed |

- The instructor actually hit the V2 disjointedness problem in a research agent he built.
- V2 steps are all feasible for an LLM (plus a search tool); self-critique in V3 is also something LLMs do reasonably well.

### Example 2: customer order and invoice tasks
| Task | Decomposition | Implemented by |
|---|---|---|
| Order inquiry | 1. Extract sender, order, order number | LLM |
| | 2. Find customer records | LLM + database query function |
| | 3. Write and send reply | LLM + email API |
| Invoice (after PDF to text) | 1. Extract biller, address, due date, amount | LLM |
| | 2. Check and save as new database entry | LLM + database update function |

- If a single step is too complex for one LLM call, decompose it further (see [Improving Components](#16-improving-components)).

---

## 6. Building Blocks

| Category | Block | Use |
|---|---|---|
| AI models | LLMs | Generate text, extract information, decide what to call |
| | Large multimodal models | Process images or audio |
| | Specialized models | PDF-to-text, text-to-speech, image analysis |
| Software tools | APIs | Web search, real-time weather, email, calendar |
| | Retrieval | Database queries; RAG (retrieval-augmented generation): find the most relevant text in a large text database |
| | Code execution | LLM writes code and runs it on your computer (see [section 9.8](#98-code-execution)) |

- Building a workflow = sequencing these blocks to carry out the target work.
- Knowing the available blocks helps you envision what you can build.

---

## 7. Design Patterns

Design patterns are ways to combine building blocks into more complex workflows.

| Pattern | Idea | Control / maturity |
|---|---|---|
| Reflection | LLM examines and improves its output | Simple to implement; often a nice boost |
| Tool use | LLM calls functions | Greatly expands what it can do |
| Planning | LLM decides the sequence of actions | Harder to control, more experimental |
| Multi-agent collaboration | Specialized agents work together | Harder to control, unpredictable |

- Reflection is detailed in section 8, tool use (including code execution and MCP) in section 9, planning in section 10, and multi-agent systems in section 11.

---

## 8. Reflection

- LLMs, like humans, can reread and improve their own output.
- Surprisingly easy to implement and used by Ng in many applications.
- Not magic: not always 100% correct, but often a performance bump, sometimes modest.
- The reflecting model can be the **same or a different** LLM, with a different prompt.

```mermaid
flowchart TD
  A[Prompt] --> B[LLM] --> C[Output V1] --> D["LLM (reflection prompt)"] --> E["Output V2 (final)"]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class B,D llm
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class C step
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class E output
```

- The simple version is a hard-coded two-step workflow.

### Example: email
| Draft V1 problem | Fix in V2 |
|---|---|
| "Next month" does not say which dates Tommy might be free | "Hey Tommy, are you free for dinner on the 5th to the 7th?" |
| Typo | Corrected |
| Missing signature | Name added |

### Example: code
```mermaid
flowchart TD
  A[Task] --> B[LLM writes code V1]
  B --> C["Check for bugs, correctness, style, efficiency;<br/>give constructive criticism"]
  C --> D[Critique] --> E[LLM] --> F[Code V2] --> G[Run code / unit tests] --> H[Output, errors] --> I[LLM] --> J[Code V3]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class B,E,I llm
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class C,D,F,H step
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class G tool
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class J output
```
- The same model can find problems in its own code when prompted this way.
- External feedback: e.g. running V1 raises a syntax error; passing output and error logs back gives a much better V2.
- Multi-agent preview: a **critic agent** is just an LLM prompted with a role ("your role is to critique code..."). Coder and critic iterate.

### Choosing models
- Different LLMs have different strengths, so try different models (and combinations) for generation and reflection.
- **Reasoning (thinking) models** are good at finding bugs and may reflect better than non-reasoning models.
- Typical setup: direct generation for the draft, reasoning model for review.

### Evidence vs direct generation
- Multiple studies show reflection beats direct generation on a variety of tasks.
- Chart adapted from Madaan et al.: several tasks and models (e.g. GPT-3.5, GPT-4).

| Chart element | Meaning |
|---|---|
| Light bar | Zero-shot |
| Dark bar (adjacent) | Same model with reflection |
| Blue / green / red | Different models |

- For many applications the reflection bar is clearly higher.
- Results vary by application: a lot on some, a little on others, barely any on others.

### Use cases
| Output | Possible problem | Reflection check |
|---|---|---|
| HTML table | Incorrect formatting | Validate the HTML (limited gain for basic HTML, which LLMs handle well) |
| Complex structured data (deeply nested JSON) | Bugs | Inspect structure (more likely to help) |
| Instructions (e.g. brewing a perfect cup of tea) | Missing steps | Check coherence and completeness |
| Domain names | Unintended meaning, hard to pronounce | Check connotations and pronunciation |
| Email | Wrong tone, facts or promises | Check tone and verify accuracy |

- Domain name checking is used at AI Fund (one of Ng's teams) to brainstorm startup names.

### Example reflection prompts
**Domain names**
```text
Review the domain names you suggested.
Check if each name is easy to pronounce.
Check if each name might mean something negative in English or other languages.
Output a short list of only the names that satisfy these criteria.
```

**Email**
```text
Review the email first draft.
Check the tone.
Verify that all facts, dates and promises are accurate.
Based on any problems found, write the next draft.
```
- Fact checking works only if the facts and dates used for the draft are in the LLM context.

### Prompt writing tips
- State clearly that you want a review/reflection of the first draft.
- Specify clear criteria you care about; this guides the critique.
- Read prompts written by others, e.g. inside well-built open-source software (see also [model intuition](#163-building-intuition-about-models)).

### Chart generation workflow
**Data:** coffee machine sales (drink such as latte, cappuccino, hot chocolate; time of sale; price) in a CSV file.
**Task:** plot comparing Q1 coffee sales in 2024 and 2025.

```mermaid
flowchart TD
  A[Prompt + CSV] --> B[LLM] --> C[Code V1] --> D[Execute] --> E[Plot V1]
  C --> M["Multimodal LLM: look at image,<br/>critique, write improved code"]
  E --> M
  M --> F[Code V2] --> G[Execute] --> H[Plot V2]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class B,M llm
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class C,E,F step
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class D,G tool
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class H output
```

| Version | Result |
|---|---|
| V1 | Stacked bar chart: hard to read, not a good visualization |
| V2 | Regular grouped bars separating 2024 and 2025: clearer, more pleasing |

- **Multimodal LLMs** accept images and use visual reasoning to find improvements.

#### Model and prompt setup
| Stage | Model example | Prompt contents |
|---|---|---|
| Generation | OpenAI GPT-4o, GPT-5 or similar | Write Python code to generate the visualization |
| Reflection | Possibly a different or reasoning model | Role: expert data analyst giving constructive feedback |

Reflection inputs and instructions:
- Inputs: code V1, the generated plot, optionally the conversation history of how the code was generated.
- Criteria: readability, clarity, completeness.
- Output: critique, then new code implementing the improvements.

### Reflection with external feedback
Reflection is **much more powerful** when it receives new information from outside the LLM.

#### Performance over tuning time
```mermaid
flowchart TD
  A["A: prompt engineering only<br/>improves, then plateaus"] -->|add reflection| B["B: tuned reflection<br/>higher level"]
  B -->|add external feedback| C["C: reflection + external feedback<br/>much higher level"]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class B step
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class C output
```

| Curve | Behavior |
|---|---|
| A: prompt engineering only | Improves, then plateaus |
| B: add reflection, tune its prompt | Bump (small or large), adds complexity |
| C: add external feedback, tune both | Can reach a much higher level |

- If prompt tuning shows diminishing returns, consider reflection, ideally with external feedback, and earlier rather than later.

#### Why it works
- Without external input, the LLM reflects on the same information it already had.
- Code or tools can produce **new facts** about the first output.

```mermaid
flowchart TD
  A[LLM] --> B[Output V1] --> C[Tool / code check] --> D[New facts] --> E[Reflection LLM] --> F[Output V2]
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class A,E llm
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class B,D step
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class C tool
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class F output
```

#### Examples
| Problem | Tool | Feedback given to the LLM |
|---|---|---|
| Code errors | Code execution | Output and error messages; write a new version |
| Email mentions competitors | Pattern matching (regex) | Names found; rewrite without them |
| Inaccurate or incomplete facts in an essay | Web search / trusted sources | Retrieved snippet; improve the text |
| Text over word limit (blog post, paper abstract) | Word count code | Exact count; try again |

- Fact check example: "The Taj Mahal was built in 1648" is incomplete; it was commissioned in 1631 and finished in 1648.
- LLMs are still not very good at exact word limits.

---

## 9. Tool Use

### 9.1 What tools are
- **Tool use** = letting the LLM decide when it wants to *request* that a function be called, to take an action, gather information, or do something else.
- **Tools** = functions we provide to the LLM that it can request to call.
- The LLM only **requests** the call; it does not run the function itself. Developers often say "the LLM calls the tool" as a shorthand.
- Analogy: humans can do much more with tools (hammers, spanners, pliers) than with bare hands; LLMs can do much more when given functions to request.
- Motivation: an LLM trained months ago doesn't know the current time and can at best say *"Sorry, I don't have access to the current time."* Give it a `get_current_time` function and it can answer usefully.

### 9.2 Flow of a tool call
```mermaid
flowchart TD
  P["Input prompt: What time is it?"] --> L["LLM (looks at the set of available tools)"]
  L -->|decides to call a tool| T{{"get_current_time()"}}
  T -->|returns 3:20 pm| H["Value fed back into conversation history"]
  H --> L2["LLM generates final output"] --> O["It is 3:20 pm"]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class P input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class L,L2 llm
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class T tool
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class H step
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class O output
```

### 9.3 The LLM decides whether to use a tool
- It is up to the LLM whether to use any tool at all.
- Example: *"How much caffeine is in green tea?"* does not need the current time, so the LLM answers directly **without** calling `get_current_time`.
- **Slide notation:** a **dashed box** on top of the LLM = a set of tools is provided for the LLM to choose from when it deems appropriate.

| Approach | Who decides to call? | Example |
|---|---|---|
| Hard-coded step | Developer | Research agent always does a web search at a fixed point |
| Tool use (dashed box) | LLM | LLM chooses whether to request `get_current_time` |

### 9.4 What tools can be used for
| Request / need | Tool | What happens |
|---|---|---|
| "Find Italian restaurants near Mountain View, California" | Web search | LLM searches "restaurants near Mountain View, California" and uses the results to generate output |
| Best coffee maker according to reviewers | Web search | Same pattern |
| "Show me customers who bought white sunglasses" (retail store) | Database query tool | LLM looks up the sales table for entries where white sunglasses were sold and uses them to generate output |
| "$500 deposited for 10 years at 5% interest, what would I have?" / compound interest on $100 | Interest calculation tool, or code execution | Function (or generated code) calculates the answer |
| Math, data analysis | Computation tools | - |
| Gather information | Web fetch, databases | - |
| Productivity | Email, calendar | - |
| Media | Image processing and more | - |

- Alternative for calculations: let the LLM write a mathematical expression as code and evaluate it (see [9.8](#98-code-execution)).
- **Developer's job:** think through what the app should really do, then create the functions/tools the LLM needs (restaurant recommender, retail question answerer, finance assistant, ...). Different applications need different tools.

### 9.5 Multiple tools
- Many use cases need several tools for the LLM to choose from.
- **Calendar assistant** request: *"Find a free slot on Thursday in my calendar and make an appointment with Alice."*

| Tool | Purpose |
|---|---|
| `checkCalendar` | See when the user is free |
| `makeAppointment` | Send a calendar invite and add it to the calendar |
| `deleteAppointment` | Cancel an existing calendar entry |

```mermaid
flowchart TD
  R[User request] --> L1[LLM] -->|1| C{{checkCalendar}} -->|free times on Thursday| L2["LLM picks a slot, e.g. 3 pm"]
  L2 -->|2| M{{makeAppointment}} -->|confirmation fed back| L3[LLM]
  L3 --> O["Your appointment is set up with Alice at 3 pm Thursday"]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class R input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class L1,L2,L3 llm
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class C,M tool
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class O output
```

### 9.6 How a tool call really works
- An LLM is trained only to generate output text (tokens), so a function call is really **text in a specific format** that tells your code to run the function and hand back the result.
- Today's leading LLMs are trained directly to use tools. The older prompt-based method (below) is shown only for understanding.

#### Old prompt-based approach
1. **Implement** the function (e.g. `getCurrentTime`).
2. **Tell the LLM** in the prompt: you have a tool `getCurrentTime`; to use it, print `FUNCTION: getCurrentTime`; if I see this text I will call it.
3. User asks *"What time is it?"* -> the LLM outputs `FUNCTION: getCurrentTime`.
4. **Developer code** scans the LLM output for the all-caps `FUNCTION` text and extracts the function name (and arguments).
5. Developer code **calls the function** and gets the result (e.g. "8 a.m.").
6. Developer code **feeds the result back** into the conversation history (user prompt, the function-call request, the result).
7. LLM generates the final response: *"It is 8 a.m."*

```mermaid
flowchart TD
  U[User] --> L["LLM outputs: FUNCTION: getCurrentTime"]
  L --> D["Developer code detects the text and calls the function"]
  D -->|8 a.m.| H["Result added to conversation history"]
  H --> L2["LLM: It is 8 a.m."]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class U input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class L,L2 llm
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class D tool
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class H step
```

- With 3-4 functions, tell the LLM to print `FUNCTION`, then the function name, and possibly arguments.

#### Example with an argument (time zone)
- Function gets the time in a **specified time zone** (the argument). Use case: *"What time is it in New Zealand?"*
- The system prompt says to write `getCurrentTime` followed by the time zone (abbreviated here; in practice include more detail on what the function is and how to use it).

| Step | What happens |
|---|---|
| 1 | LLM realizes it needs New Zealand time |
| 2 | LLM outputs `FUNCTION: getCurrentTime Pacific/Auckland` (Auckland is a major NZ city, so this is the NZ time zone) |
| 3 | Developer code finds the `FUNCTION` text and extracts the call |
| 4 | Developer calls `getCurrentTime("Pacific/Auckland")` -> e.g. 4 a.m. |
| 5 | Result is fed back to the LLM |
| 6 | LLM outputs: *"It is 4 a.m. in New Zealand."* |

#### General process
1. **Provide the tool:** implement the function and tell the LLM it is available.
2. The LLM decides to call it and generates a specific output telling you to call the function.
3. **You call the function** and get its output.
4. **Give the output back** to the LLM.
5. The LLM continues: usually the final output, but it may decide to **call yet another tool**, and the process continues.

#### Old vs modern syntax
| | Old (prompt-based) | Modern |
|---|---|---|
| Tool request format | Custom text such as all-caps `FUNCTION` | LLM trained on a specific syntax to clearly request tool calls |
| Developer burden | Prompt the LLM to print it, search the output for it | No need for either |
| Assessment | Clunky | Cleaner (next section) |

### 9.7 Modern syntax with the AISuite library
- **AISuite**: open-source package (built by Andrew Ng and friends) that makes it easy to call **multiple LLM providers**; syntax is very similar to **OpenAI's**.
- Starting function: `getCurrentTime` without the time zone argument.

`response = client.chat.completions.create(...)`

| Parameter | Meaning |
|---|---|
| `model` | Which model to use (example: OpenAI `gpt-4o`) |
| `messages` | Array of messages to pass to the LLM |
| `tools` | List of tools the LLM can use (here just `getCurrentTime`) |
| `max_turns` | Ceiling on how many times the LLM may request one tool after another (prevents an infinite loop); Ng usually sets **5**; rarely hit unless the code is unusually ambitious |

#### How the function is described to the LLM
- AISuite **automatically describes** the function (no long manual prompt needed) by reading its **docstring/comments**.
- Behind the scenes it builds a **JSON schema**, which is what is actually passed to the LLM.

```mermaid
flowchart TD
  A["Python function + docstring"] --> B[AISuite] --> C[JSON schema] --> D[LLM]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class B tool
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class C step
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class D llm
```

| Schema element | Source |
|---|---|
| Name (`getCurrentTime`) | Function name |
| Description | Docstring: tells the LLM what the function does so it can decide when to call it |
| Parameters (time zone version) | Parameter documentation in the docstring: tells the LLM how to produce arguments, e.g. `America/New_York` or `Pacific/Auckland` |

- Some APIs require you to **build this JSON schema manually**; AISuite does it for you.

#### What executing the call does
1. Uses the OpenAI `gpt-4o` model.
2. Checks if the LLM wants a function called.
3. If so, **AISuite calls the function for you** (no need to do it yourself).
4. Feeds the function output back to the LLM.
5. Repeats up to the max turns (5), then returns the response.

- All wrapped in the single `client.chat.completions.create` call; other LLM interfaces require you to do the call-and-feed-back step manually.
- Once you give an LLM a few functions it can **take action** or **get more information** to fulfil requests.
- Of all tools, one is special: code execution.

### 9.8 Code execution
- Give the LLM the flexibility to **write code**, with a tool that **executes** it: code can do a lot of things.
- Ng has been "surprised and delighted" by the cleverness of LLM-written code; many LLM trainers do special work to make code execution work well.

#### Why: math word problems
| Approach | Result |
|---|---|
| One tool per operation (`add`, `subtract`, `multiply`, `divide`) | "Add 13.2 + 18.9" works, but "square root of 2" needs a new tool, then exponentiation, and so on; a scientific calculator has too many buttons to build a tool for each |
| LLM writes code | Flexible: square roots, interest calculations, much harder math |

#### How it works
Prompt: *"Write code to solve the user's query. Return your answer as Python code delimited with `<execute_python>` and `</execute_python>` tags."*

```mermaid
flowchart TD
  Q["Query: What is the square root of 2?"] --> L["LLM outputs code between the tags (2 lines)"]
  L --> X["Regex pattern matching extracts the code"]
  X --> E["Execute code: 1.4142..."]
  E --> L2["Result passed back to LLM"] --> A["Nicely formatted answer"]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class Q input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class L,L2 llm
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class X step
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class E tool
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class A output
```

| Way to execute | Notes |
|---|---|
| Python's built-in `exec` | Runs whatever code is passed in; very powerful but has security implications |
| Sandbox tools (e.g. **Docker**, **E2B**, a lightweight sandbox) | Safer environment |

- **Error feedback** (link to [reflection with external feedback](#reflection-with-external-feedback)): if execution fails, pass the error message back so the LLM can reflect, revise, and try again one or two more times for a more accurate answer.

#### Risks and best practice
- Running arbitrary LLM-generated code has a **small chance of something bad happening**.
- Real example: a team member's highly agentic coder removed `*.py` files in a project directory, then apologized ("an incredibly stupid mistake") after already deleting many Python files. No real harm because the project was **backed up on a GitHub repo**; it would have been bad without a backup.
- The risk per line of code is low; candidly, many developers run LLM code without much checking.
- **Best practice:** run code in a **sandbox** (Docker, E2B) to lower the risk of data loss, leakage of sensitive data, and damage to your system.

### 9.9 MCP (Model Context Protocol)
- A standard **proposed by Anthropic**, now adopted by many companies and developers, to give an LLM access to **more context and more tools**.
- Large and growing developer ecosystem; important and increasingly used for LLM-based apps.

#### The problem it solves
- Without a standard, each developer writes wrappers around the APIs of Slack, Google Drive, GitHub, a Postgres database, etc., and every other team repeats the same integrations.

| | Without MCP | With MCP |
|---|---|---|
| Total community work (M applications, N tools) | **M x N** | **M + N** |
| Reason | Everyone builds custom wrappers per data source | Standard way for applications to access tools and data sources |

- Initial design focused on **giving context / fetching data**: early tools mostly fetched data, which the MCP docs call **resources**. MCP covers both data (resources) and general functions.

#### Clients and servers
| Role | Description | Examples |
|---|---|---|
| **MCP client** | Application that wants tools or data | Claude desktop app; your own app (you can build your own client) |
| **MCP server** | Software wrapper giving access to data or letting you take actions on a resource | GitHub, Slack, Google Drive servers (you can build your own server to offer resources to others) |

```mermaid
flowchart TD
  A["MCP client (app + LLM)"] <--> B["MCP server (wrapper)"] <--> C["Slack / GitHub / Google Drive / Postgres ..."]
  style A fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  style B fill:#dcf5dc,stroke:#43a047,color:#1f2937
  style C fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
```

- There is a rapidly growing list of both clients and servers.

#### Demo: Claude desktop app + GitHub MCP server
| Query | MCP request | Result |
|---|---|---|
| "Summarize the readme.markdown from the GitHub repo at this URL" (an AISuite repo) | Client asks the GitHub MCP server to get `readme.markdown` from the AISuite repo | Long response fed to the LLM as context; LLM writes the summary |
| "What are the latest pull requests?" | Different GitHub MCP tool: list pull requests (AISuite repo, sorted by updated, list 20, ...) | Response fed to the LLM; LLM writes a text summary of the latest PRs |

- deeplearning.ai has a short course that goes deeper into MCP.

---

## 10. Planning

- Design patterns for **highly autonomous agents**: the sequence of steps is not hard-coded; the agent decides which steps to take.
- The LLM, not the developer, decides the sequence of actions or tool calls.

### How planning works

1. Give the LLM a set of tools, each with a description.
2. Ask it to return a **step-by-step plan** for the user's request.
3. Pass each step's text to an LLM with context (user query, available tools, background, previous step output) to execute it.
4. Feed the last output back to generate the final answer.

- Real plans are usually more detailed than one-line steps.

```mermaid
flowchart TD
  A[User request + tool descriptions] --> B[LLM writes plan]
  B --> C[LLM executes step 1 with a tool]
  C --> D[LLM executes step 2 using step 1 output]
  D --> E[LLM executes step 3 using step 2 output]
  E --> F[LLM writes final answer]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class A input
  class B,C,D,E llm
  class F output
```

### Example: sunglasses store customer service

Query: "Do you have any round sunglasses in stock under $100?" (inventory is stored in a database).

| Tools |
|---|
| Get item descriptions, check inventory, get item price, check past transactions, process item sale, process item return, and so on |

| Plan step | Tool | Purpose |
|---|---|---|
| 1 | Get item descriptions | Find the round sunglasses (two pairs found) |
| 2 | Check inventory | See which of them are in stock |
| 3 | Get item price | Keep those under $100 |
| Final | - | "Yes, we have classic sunglasses" |

- A different request gets a different plan. "Return the gold-frame glasses I bought, not the metal-frame ones": check past purchases, use item descriptions to find the gold-frame pair, then process the return.
- One agent can cover a much wider range of tasks, with many tools in many orders.

### Example: email assistant

Request: reply to Bob's dinner invitation in New York, confirm attendance, and archive his email.
Tools: search, move, delete, and send email.

```mermaid
flowchart TD
  A[Request] --> B["search email: Bob's email mentioning dinner and New York"]
  B --> C[send email: confirm attendance]
  C --> D[move email: Bob's email to archive]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class A input
  class B,C,D tool
```

### Example: chaining specialized models (HuggingGPT paper)

Task: generate an image of a girl reading a book in the same pose as a boy in a given image, then describe the new image by voice.

```mermaid
flowchart TD
  A[Boy image] --> B[Pose detection] --> C["Pose-to-image (girl)"] --> D[Image-to-text] --> E[Text-to-speech]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class A input
  class B,C,D,E tool
```

- The LLM decides the sequence of API calls; results can be delightful.

### Plan formats

Ask for a structured plan so downstream code can parse the steps and execute them reliably, one at a time. The system prompt lists the tools and describes the format in detail.

| Format | Reliability |
|---|---|
| JSON | Good option; clear keys and values; leading LLMs generate it well |
| XML | Good option; tags clearly mark each step and its number |
| Markdown | Used by fewer developers; slightly more ambiguous to parse |
| Plain text | Least reliable |

Illustrative JSON shape (step, description, tool, arguments):

```json
[
  {"step": 1, "description": "Find round sunglasses", "tool": "get_item_descriptions", "args": {"query": "round"}},
  {"step": 2, "description": "Check stock", "tool": "check_inventory", "args": {"items": "results of step 1"}}
]
```

### Planning with code execution

- Instead of a JSON plan run step by step, the LLM **writes code** that expresses the whole plan, and you execute it.

**Problem with many small tools** (coffee machine sales spreadsheet):

| Query | With tools such as get column max / mean / min / median, filter rows, sum rows |
|---|---|
| What is the most expensive coffee? | Easy (get column max) |
| Which month had the highest hot chocolate sales? | Possible but convoluted: filter and compute for each of 12 months, then take the max |
| How many unique transactions last week? | Not possible; needs a new tool (get unique entries) |
| What were the amounts of the last five transactions? | Needs yet another tool |

- Teams keep adding tools for edge cases: **brittle and inefficient**.

**Better:** prompt "Write code to solve the user's query. Return your answer as Python code delimited with `<execute_python>` tags."

| Query | Plan expressed in pandas code |
|---|---|
| Amounts of last five transactions | Load CSV -> parse date column -> sort by date -> select last five -> show price column |
| Unique transactions last week | Read CSV and parse dates -> define time window -> filter rows -> drop duplicates and count |

- Python and libraries such as pandas offer hundreds or thousands of functions that the LLM has seen a lot of data on, so it can combine them into rich plans.
- Use it when the task can plausibly be done in code; some applications still need custom tools.
- Run the code in a **sandbox** (best practice, though many developers don't).

**Research evidence** (diagram adapted from Xingyao Wang et al.), across many models on the tasks examined:

```mermaid
flowchart TD
  A["Plan as code (best)"] --> B[Plan as JSON] --> C["Plan as plain text (weakest)"]
  classDef best fill:#dcf5dc,stroke:#43a047,color:#1f2937
  classDef mid fill:#fff3c4,stroke:#e0a800,color:#1f2937
  classDef low fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A best
  class B mid
  class C low
```

### Maturity and trade-offs

| Aspect | Detail |
|---|---|
| Works very well | Highly agentic coding: plan components, form a checklist, build (and maybe test) one at a time |
| Elsewhere | Still experimental, growing, not widespread |
| Advantage | No hard-coded sequence; much wider range of tasks |
| Disadvantage | Harder to control; the plan is unknown until runtime |

---

## 11. Multi-Agent Systems

- Several agents collaborate to complete a task.
- Why, if it is the same LLM on one computer? Like splitting a program into processes or threads on one CPU, it helps the developer decompose work.
- Mental model: instead of hiring one person, hire a team with 3-4 roles, then build each subtask one at a time.
- Build an agent by prompting an LLM to play a role and giving it the tools that role needs.

Example researcher prompt:

```text
You are a research agent, expert at analyzing market trends and competitors.
Carry out online research on market trends for the sunglasses product
and summarize what competitors are doing.
```

### Example teams

| Task | Roles |
|---|---|
| Marketing brochure | Researcher, graphic designer, writer |
| Research article | Researcher, statistician, lead writer, editor |
| Legal case | Associates, paralegals, investigator |
| Software development (ChatDev, by Chen Qian and collaborators) | CEO, programmer, tester, designer, and so on |

### Marketing team roles

| Agent | Job | Tools |
|---|---|---|
| Researcher | Analyze market trends and competitors | Web search |
| Graphic designer | Visualizations and artwork | Image generation and manipulation APIs; code execution for charts |
| Writer | Turn research into report text and marketing copy | None beyond the LLM |

- An editor agent can be added to polish the result.

**Benefits:** focus on one agent at a time; collaborators build different agents in parallel; agents can be reused (a general graphic designer for brochures, social posts, web pages). Research shows better outcomes on many complex tasks, e.g. writing biographies and choosing chess moves.

### Communication patterns

Designing them is complex, like designing an org chart, and is an active research area.

| Pattern | How it works | Use |
|---|---|---|
| Linear | Each agent passes output onward | One of the two most common |
| Hierarchical (one level) | A manager delegates and collects results | One of the two most common |
| Deeper hierarchy | Agents call their own sub-agents | Less frequent; much more complex |
| All-to-all | Anyone can message anyone at any time | Experimental; hard to predict |

#### Linear

Summer sunglasses campaign: research report -> visualizations and artwork -> final brochure.

```mermaid
flowchart TD
  A[Prompt] --> R[Researcher] --> G[Graphic designer] --> W[Writer] --> O[Brochure]
  R --> W
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class A input
  class R,G,W llm
  class O output
```

#### Hierarchical (planning with agents)

- Like planning with tools, but the tools are replaced by **agents**. Prompt: you are a marketing manager with this team of agents; return a step-by-step plan.
- Plan: researcher reports back -> graphic designer creates images -> writer drafts report -> manager reflects and improves it.
- The manager is effectively a **fourth agent**. It is simpler for workers to report back to the manager than to pass results to each other.

```mermaid
flowchart TD
  M[Marketing manager] <--> R[Researcher]
  M <--> G[Graphic designer]
  M <--> W[Writer]
  classDef manager fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class M manager
  class R,G,W llm
```

#### Deeper hierarchy

```mermaid
flowchart TD
  M[Marketing manager] --> R[Researcher]
  M --> G[Graphic designer]
  M --> W[Writer]
  R --> R1[Web researcher]
  R --> R2[Fact checker]
  W --> W1[Style writer]
  W --> W2[Citation checker]
  classDef manager fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  classDef sub fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class M manager
  class R,G,W llm
  class R1,R2,W1,W2 sub
```

#### All-to-all

```mermaid
flowchart TD
  M[Marketing manager] <--> R[Researcher]
  M <--> G[Graphic designer]
  M <--> W[Writer]
  R <--> G
  R <--> W
  G <--> W
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class M,R,G,W llm
```

- Each agent is told about the other three. A message is added to the receiver's context; the receiver decides when to reply.
- Stops when all agents declare they are done, or when one (e.g. the writer) judges the result good enough.
- Suits applications that tolerate some chaos: if the output is poor, just run it again.

- Many software frameworks make multi-agent systems and these patterns easy to build.

---

## 12. Example Project: Research Agent

- Sample input: "How do I build a new rocket company to compete with SpaceX?"
- Output: comprehensive Markdown report (intro, background, findings, ...), which noted this would be a tough startup to build.
- Much more thoughtful than a single prompt, because it finds, downloads and reasons over multiple sources.

```mermaid
flowchart TD
  A[Topic] --> B[Plan research] --> C[Web search + fetch pages] --> D[Synthesize and rank findings] --> E[Draft outline] --> F["Editor agent (coherence review)"] --> G[Markdown report]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class B,C tool
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class D,E step
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class F llm
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class G output
```

- Andrew Ng has built specialized research agents for complex legal/compliance documents, healthcare and business product research.
- The ideas transfer to other applications and to custom research agents.
- Its evals and error analysis are worked through in sections 13-17.

---

## 13. Evaluation (Evals)

### 13.1 Why evals, and when to start
- A disciplined eval and error-analysis process is one of the biggest predictors of how well a team builds agentic workflows; teams that execute well drive this process, less efficient teams don't.
- It is hard to know in advance where a system will work and where it won't, so problems are very hard to anticipate. **Build a quick-and-dirty system first** (safely and responsibly, with no data leaks), examine its outputs, and let the prototype decide what to improve. Weeks of theorizing is less useful.
- Evals also measure the gain of a change before keeping it (e.g. reflection adds a step and slows the system slightly) and guide prompt tuning.
- Looking at the prototype's output even helps decide **what to put the most effort into evaluating**.

```mermaid
flowchart TD
  A["Build quick-and-dirty system (safely)"] --> B[Read many outputs] --> C[Spot failures]
  C --> D{"Know how to fix it?"}
  D -->|Yes| E[Just fix it]
  D -->|"No, longer process needed"| F[Add an eval] --> G[Improve system, track the metric]
  E --> B
  G --> B
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class B,C,E,F,G step
  classDef check fill:#fff3c4,stroke:#e0a800,color:#1f2937
  class D check
```

### 13.2 Eval levels and error analysis
| Technique | What it examines |
|---|---|
| End-to-end eval | Output quality of the entire agent (from the input, e.g. the user prompt, to the final output) |
| Component-level eval | Output quality of a single step (section 15) |
| Error analysis | Reading intermediate outputs (**traces**) of every step to find improvement opportunities (section 14) |

- End-to-end and component-level evals drive different parts of development.

### 13.3 Types of evals: two axes
- Build evals that reflect what you see or worry about going wrong in your application.
- **Axis 1, how the output is judged:** objective (code) vs subjective (LLM-as-a-judge).
- **Axis 2, ground truth:** does each example have its own correct answer, or is there one fixed target or rubric for all?

| | Objective (yes/no) | Subjective (free text, images) |
|---|---|---|
| Evaluator | Code | LLM-as-a-judge, preferably with a rubric |
| Needs | Rules or ground truth examples | Rubric design and tuning for calibration |
| Effort | Usually easier to manage | More tuning |
| Example | Competitor mentioned? SQL answer correct? | Essay or plot quality |

**The 2x2 grid (with the examples above and below)**

| | **Per-example ground truth** | **No per-example ground truth** |
|---|---|---|
| **Code (objective)** | Invoice due-date extraction (each invoice has its own date); SQL answers (each question has its own correct answer) | Caption word count (target is 10 for all); competitor mentions (same name list for all) |
| **LLM-as-a-judge (subjective)** | Gold-standard talking points in research essays (different per topic; many ways to mention them) | Plot or essay graded with a rubric (same rubric for every chart/essay) |

### 13.4 Objective evals (code)

#### Competitor mentions (no per-example ground truth)
- Order-inquiry agent says things like "we're much better than our competitor, CompCo" or "Unlike RivalCo, we make returns easy".
- Businesses may not want this because it creates awkward situations.
- Eval: code searches outputs for a named list (CompCo, RivalCo, the other co).
- Metric: responses mentioning a competitor / total responses.

#### SQL queries with reflection (per-example ground truth)
Retail store question, e.g. "Which color product has the highest total sales?"

```mermaid
flowchart TD
  A[Question] --> B[LLM: SQL V1] --> C["LLM (same or different): reflect"] --> D[SQL V2] --> E[Execute on database] --> F[LLM answers the question]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class B,C,F llm
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class D step
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class E tool
```

**Method**
1. Collect about 10-15 prompts with ground truth answers.
2. Run without reflection (execute SQL V1).
3. Run with reflection (execute SQL V2).
4. Compare percentage of correct answers using code.

Sample questions:
- How many items were sold in May 2025?
- What is the most expensive item in the inventory?
- How many styles are carried in my store?

| Setup | Correct |
|---|---|
| Without reflection | 87% |
| With reflection | 95% |

- Shows a meaningful improvement.
- Answers are objectively right or wrong (e.g. items sold = 1,201).
- With evals in place, quickly test prompt ideas (e.g. ask for faster or clearer queries, rewrite either prompt) and pick systematically.

#### Invoice due date (per-example ground truth)
Uses the invoice workflow from [section 4](#4-applications-and-difficulty).

**Finding the problem:** go through ~10-20 invoices and note results in a document or spreadsheet.

| Invoice | Result |
|---|---|
| 1 | Fine |
| 2 | Confused the **invoice (issue) date** with the **due date** |
| 3, 4 | Fine |
| ... | Many more date mix-ups |

- Conclusion: a common error mode is dates, and we need the due date to pay on time. Improve the system **and** write an eval for due-date accuracy.
- If the biller address were wrong instead (unusual biller names, international billers with non-English letters), build an eval for the biller address.

**Building the eval**

| Step | Detail |
|---|---|
| 1. Eval set | Find 10-20 invoices; write each due date by hand in year-month-day format (e.g. August 20th, 2025 -> `2025-08-20`) |
| 2. Prompt | Tell the LLM to always output the due date as year-month-day |
| 3. Extraction | Regex: 4 digits (year), 2 (month), 2 (day) pulls out the single due date |
| 4. Compare | Code checks `extracted_date == ground_truth` |
| 5. Iterate | With ~20 invoices, tweak prompts and other parts and watch the % correct rise |

- The eval set can **grow over time** if the first 20 examples are too few or don't cover all the cases, so that it reflects your judgment of satisfactory performance.

#### Caption length (no per-example ground truth)
Marketing assistant that writes Instagram captions of **at most 10 words**.

```mermaid
flowchart TD
  A["Product image (e.g. sunglasses) + query: write a caption to sell these sunglasses"] --> B["LLM or large multimodal model analyzes image and query"] --> C[Caption]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class B llm
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class C output
```

| Product | Words | Verdict |
|---|---|---|
| Sunglasses | 17 | Too long |
| Coffee machine | - | OK |
| Stylish hat | - | OK |
| Blue shirt | 14 | Too long |
| Blender | 11 | Too long |

- The text mostly sounds fine, but the LLM struggles with the length guideline, so build an eval for it.
- **Eval steps:** create 10-20 test examples -> run each through the system -> measure the **word count** with Python code -> compare with the 10-word target (the example code is `if word_count == 10: correct += 1`, while the requirement is at most 10).
- **Difference from invoices:** the target (10) is the same for every example, so there is **no per-example ground truth**; invoices needed a custom correct due date per example.
- These evals also apply to much more complex generation workflows.

### 13.5 Subjective evals (LLM-as-a-judge)

#### Research agent: gold-standard talking points (per-example ground truth)
Uses the research agent from [section 12](#12-example-project-research-agent).

| Prompt | Observation |
|---|---|
| Article on recent breakthroughs in black hole science | Missed a high-profile result with news coverage (unsatisfactory) |
| Renting vs buying a home in Seattle | Seems to do a good job |
| Robotics for harvesting fruit | Didn't mention a leading equipment company |

- Conclusion: it sometimes **misses a key point a human expert writer would have captured**, so measure how often it captures the most important points.
- **Eval design:** write example prompts (black holes, robotic harvesting, ...); for each, write **3-5 gold-standard discussion points** (different per example); use an **LLM-as-a-judge** to count how many are mentioned.
- **Example judge prompt:** *"Determine how many of the five gold standard talking points are present in the provided essay."* Inputs: essay text and gold points (plus optional prompts). Output: a **JSON object with two keys**, a **score (0-5)** and an **explanation**, giving a score per prompt in the eval set.
- **Why a judge:** there are many ways to mention a point, so regex or simple pattern matching works poorly; it is a slightly more subjective check (e.g. whether "event horizons" were adequately mentioned).

#### Essay scoring (no per-example ground truth)
```text
Assign the following essay a quality score from 1 (worst) to 5 (best): {essay}
```
(`{essay}` = the generated essay inserted into the prompt)

| Report topic | Judge score |
|---|---|
| Recent developments in black hole science | 3 |
| Using robots to harvest fruit | 4 |

- Scores should rise as the agent improves.
- Caveat: LLMs are not very good at 1-5 ratings. Ng rarely uses this; some use it as a first cut. Rubric grading (below) is more consistent.

#### Which plot is better? (no per-example ground truth)
**Approach A: pairwise comparison with LLM-as-a-judge (not recommended)**
- Give a multimodal LLM both plots and ask which is better; adding criteria (clarity, appearance) is possible.

| Known issue | Detail |
|---|---|
| Poor answers | Often not very good |
| Prompt sensitivity | Depends on exact judge wording |
| Weak agreement | Ranking may not match human experts |
| Position bias | Many LLMs favor the first option (some the second) |

**Approach B: rubric grading of one image at a time (more consistent)**
- Same rubric for every chart, e.g. clear axis labels, for the coffee machine sales plots (section 8).

```mermaid
flowchart TD
  A[One plot + rubric] --> B[Judge LLM] --> C["Binary score (0/1) per criterion"] --> D[Sum]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class B llm
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class C step
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class D output
```

| Criterion (example) | Score |
|---|---|
| Has a clear title? | 0 / 1 |
| Axis labels present? | 0 / 1 |
| Appropriate chart type? | 0 / 1 |
| ... (5 or 10 criteria total) | 0 / 1 |

- LLMs are poorly calibrated on direct 1-5 ratings; summing 5 (or 10) binary scores gives a more consistent total out of 5 (or 10).

**Method**
1. Collect about 10-15 user queries for coffee sales visualizations.
2. Generate images with and without reflection.
3. Score each with the rubric and compare.
4. Rerun after any change to the generation or reflection prompt.

- The same eval approaches apply to other agentic workflows.

### 13.6 Tips for designing evals
| Tip | Detail |
|---|---|
| **Quick and dirty is fine to start** | Many teams are almost paralyzed, thinking evals are a massive multi-week effort, and start later than ideal |
| **Iterate on evals too** | Just as you iterate on the workflow; start with 10-15-20 examples plus some code or an LLM judge, just to get some metrics |
| **Blend metrics with human review** | Metrics complement looking at outputs by eye; the blend drives decisions |
| **Shift trust over time** | As evals mature, rely more on metric-based evals instead of reading hundreds of outputs after each prompt tweak |
| **Fix evals that disagree with you** | If the new system feels clearly better but the eval shows no higher score, collect a larger eval set or change how you evaluate so it matches your judgment |
| **Use evals for inspiration** | For tasks automating what humans do, find where performance is **worse than an expert human**; that shows where to focus and which examples to improve |

- A further eval method (error analysis, next section) pinpoints which **component** of the system deserves attention.

---

## 14. Error Analysis and Prioritizing Next Steps

### 14.1 Why it matters
- Agentic workflows have many components; working on some is far more fruitful than on others.
- Skill at choosing where to focus makes a huge difference in improvement speed; **disciplined error analysis** is one of the biggest predictors of a team's efficiency.
- Going by **gut** can lead to months of work with little overall progress. In a complex system it is too easy to pick something and work on it for weeks without improving overall performance.

### 14.2 Research agent: possible culprits for "missing key points"
```mermaid
flowchart TD
  A[Query] --> B["(1) LLM: search terms"] --> C["(2) Web search engine"] --> D["(3) LLM: pick best sources"] --> E["(4) Web fetch"] --> F["(5) LLM: write essay"]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef llm fill:#e8e0ff,stroke:#7e57c2,color:#1f2937
  class B,D,F llm
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class C,E tool
```

| # | Component | What could be wrong |
|---|---|---|
| 1 | LLM generating search terms | Terms not great; searching for the wrong things |
| 2 | Web search engine | Engine not very good (some are better than others) |
| 3 | LLM choosing the best handful of results to download | Poor selection |
| 4 | Web fetch | Assumed to have fewer problems (if pages are fetched accurately) |
| 5 | LLM writing the essay | Ignores some points in the fetched documents |

### 14.3 Reading traces
- **Trace** = the set of outputs of all intermediate steps in one run.
- **Span** = the output of a single step (term from computer observability literature). The course mostly says "trace"; both appear online.
- Examine traces to find which component performs **significantly worse than a human expert** would; that is where room for improvement lies.

**Black-hole example walk-through**

| Step | What was found | Judgment |
|---|---|---|
| Search terms | e.g. "black hole theories Einstein", "event horizon telescope radio" | Human expert: reasonable, like what a human would do |
| Search results (URLs) | Includes e.g. "elementary school student claims to crack 30-year-old black hole mystery" from *Astro Kid News*, not rigorous or peer-reviewed | **Too many blog/popular-press articles, too few scientific articles** |
| Best five sources | Astro Kid News, SpaceBot 2000, SpaceFun News, ... | Poor, but see the blame rule below |

### 14.4 Making it systematic
- **Focus only on failures:** set aside fully satisfactory outputs; collect examples where the final output is unsatisfactory (hence "error analysis").
- Build a **spreadsheet** to count errors per component.
- **Definition of error:** a step outputs something significantly worse than a human expert would produce **given the same input to that component**.
- **Blame rule:** if the inputs to the "pick best five sources" LLM were all non-rigorous articles, don't blame that step; it did about as well as a human could with that selection.

**Example spreadsheet**

| Query | Finding |
|---|---|
| Recent developments in black hole science | Search results: too many blogs/popular press, too few scientific papers; best-five sources weak but not blamed (bad inputs) |
| Renting vs buying in Seattle | Missed a well-known blog |
| Robotics for harvesting fruit | Search terms too generic; search results also not good |

**Tally:** dissatisfied with search terms **5%** of the time vs search results **45%**.
- Double-check the search terms were truly fine (not the cause of poor results).
- If terms are fine but results aren't, look carefully at the web search engine and any parameters that could return more relevant, higher-quality results.
- Conclusion here: **fix search results first**, not the other components.

### 14.5 More examples (practice builds intuition)

#### Invoice processing (due-date errors)
Workflow from [section 4](#4-applications-and-difficulty): PDF-to-text -> LLM extracts the 4 fields -> database.

- Question: did **PDF-to-text** err, or did the **LLM pull the wrong date** from good text?
- Collect **10-100 invoices** with a wrong date (ignore correct ones); examine e.g. 20 in a spreadsheet.

| Cause category | Meaning |
|---|---|
| PDF-to-text error | Text extracted incorrectly, so even a human couldn't tell the due date |
| LLM extraction error | Text looked fine, but the LLM pulled the wrong date (e.g. invoice date instead of due date) |

- Result: **LLM data extraction caused many more errors**, so focus there, not on PDF-to-text. This avoids weeks or months tuning PDF-to-text with little effect on the final system.
- The percentages at the bottom **may not add up to 100%** because errors are **not mutually exclusive**.

#### Customer-email responder
Workflow from [section 4](#4-applications-and-difficulty): LLM extracts order info -> database query -> LLM drafts reply -> human reviews.

| Possible failure | Description |
|---|---|
| Incorrect database query | Query (SQL or other) didn't pull up the customer info |
| Corrupted database data | Query was fine but the DB lacked correct information |
| Poor email drafting | Correct data, but the email wasn't quite right |

- Sample findings: email 1, LLM asked for the wrong table/data; email 2, database error plus a suboptimal email.
- Overall result across many emails:

| Source | Finding |
|---|---|
| LLM-written database query | Most common errors (**75%** of the errors) |
| Database | Mostly correct, a few data errors |
| Email writing | Some errors (~30% of the time) |

- **Priority:** (1) improve query writing, (2) improve prompting for the final email.
- Useful even though the system gets many things right: it shows where to focus among the *remaining* errors.

### 14.6 Prioritization and habits
- Develop a habit of **looking at traces** after building a workflow, to see what each step does and whether it performs better or worse.
- Systematic error analysis (a spreadsheet) counts which component performs poorly most often.

| Situation | Priority |
|---|---|
| Component generates many errors **and** you have ideas to improve it | High |
| Component is problematic but you have no improvement ideas | Lower |

- Once you have picked a component, evaluating it individually often speeds you up (next section).

---

## 15. Component-Level Evals

### 15.1 Why not only end-to-end evals?
- Rerunning the **whole workflow** each time (e.g. after swapping the web search engine) is **expensive**.
- The complex workflow's **noise and randomness from other components** can hide small improvements in web search quality.

### 15.2 Example: web search component
- Create a list of **gold-standard web resources**: for a handful of queries an expert lists the most authoritative pages that should be found (any of them is good).
- Write code to measure how much the search output overlaps with the gold resources, using standard information-retrieval metrics such as the **F1 score** (details not essential).
- Tune web-search **hyperparameters** quickly:
  - swap search engines (Google, Bing, DuckDuckGo, Tavily, You.com, ...)
  - vary the number of results
  - vary the date range searched
- **Before finishing:** run an end-to-end eval to confirm the overall system improved.

### 15.3 Benefits
| Benefit | Detail |
|---|---|
| Clearer signal | Shows whether the component you are working on is improving, free of end-to-end noise |
| Cheaper and faster | Tune hyperparameters one at a time without rerunning end-to-end evals each time |
| Team efficiency | Different teams can each own a component with a clear metric, working on a smaller, targeted problem faster |

- When you decide to improve a component, consider whether a component-wise eval will let you go faster.
- *(Lab: "Adding a component-level eval to the research workflow.")*

---

## 16. Improving Components

Different components need different tools; these are the general patterns.

### 16.1 Non-LLM components
Examples: web search engine, text retrieval (in RAG), code execution, separately trained ML models (speech recognition, detecting people in pictures).

| Component | Tunable parameters / hyperparameters |
|---|---|
| Web search | Number of results; date range |
| RAG text retrieval | Similarity threshold (what counts as similar); **chunk size** (text is chopped into chunks for matching) |
| People detection | Detection threshold (sensitivity); trades off **false positives vs false negatives** |

- You can also **replace the component** (e.g. swap RAG search engines or providers to see if another works better).
- Techniques are diverse and depend on what the component does. The hyperparameter details aren't essential.

### 16.2 LLM-based components
| Option | Details |
|---|---|
| **Improve prompts** | Add more explicit instructions; **few-shot prompting** = add one or more concrete input -> desired-output examples (see prompting terms in [section 1](#prompting-terms)) |
| **Try a different LLM** | Easy with AISuite or similar tools; use evals to pick the best model for your app |
| **Decompose the task** | Split a too-complex step into smaller steps, e.g. a **generation step then a [reflection](#8-reflection) step**; if one step has very complex instructions, a single LLM may struggle, so break it into 2-3 LLM calls |
| **Fine-tune a model** | Last resort: much more complex and costly in developer time; can beat prompting alone if you have data; used when other options are exhausted and you need to push from, say, 90-95% to the last few points; typically only on **more mature applications** |

### 16.3 Building intuition about models
- Good intuition about how capable different LLMs are makes you more efficient at **writing prompts** and **choosing models**.
- **Example task: PII redaction.** Remove personally identifiable information from customer-call summaries (e.g. *"July 14th, 2023, Jessica Alvarez, with a social security number and address, submitted a support ticket..."*) so data can feed downstream statistical analysis. Prompt: identify all PII in the text, then return the redacted text.

| Model | Result |
|---|---|
| Smaller open-weight model (Llama 3.1, 8B parameters) | Followed instructions imperfectly: listed PII, redacted the text, then returned another list (not requested); **missed the name**; partly **failed to redact the address** |
| More capable frontier model | Correctly listed and redacted all PII |

- Larger frontier models follow instructions much better; smaller models are fairly good at simple factual questions but weaker at instruction following.
- Providers specialize: some models are better at coding, some at instruction following, some at niche facts.

**Tips to hone intuition**

| Tip | Detail |
|---|---|
| Play with models often | Try each new release on different queries, both closed-weight (proprietary) and open-weight models |
| Keep a personal set of evals | Questions you ask many models, to calibrate performance by task type |
| Read other people's prompts | Published prompts online; share prompts with friends at companies (including frontier labs); dig into prompts inside open-source packages by respected authors |
| Try many models inside your workflows | Use traces (informal), component-level or end-to-end evals to see which model suits which step |
| Track trade-offs | Performance **and** price and speed |
| Use AISuite | Makes swapping and testing models quick |

---

## 17. Latency and Cost Optimization

### 17.1 Priorities
- Advice: **get high-quality output first; optimize cost and latency later**, because quality is usually the hardest part.
- Cost and latency still matter: once the system works and is in production, running faster and cheaper has value.
- Anecdote: Ng's team shipped a workflow, got so many users that **cost became a problem**, and scrambled to bring it down, "a good problem to have."
- Personal ranking: **output quality** first, **latency** a bit lower, **cost** lowest on the list (not ignored).

### 17.2 Latency: benchmark each step
Example timing for the research agent:

| Step | Average time |
|---|---|
| Generate search terms (LLM) | 7 s |
| Web search | 5 s |
| Another step | 3 s |
| Another step | 11 s |
| Write final essay (LLM) | 18 s |

The timeline shows which components have the most room to get faster. Ideas:
- Use **parallelism** where not already used (e.g. web fetch; see [Benefits](#3-benefits)).
- Try a **smaller, slightly less intelligent model** for slow LLM steps (e.g. the 7 s and 18 s steps) if it still works well enough.
- Try a **faster LLM provider**: some have specialized hardware that serves certain LLMs much faster; compare which returns tokens fastest.

### 17.3 Cost: benchmark each step
- LLM providers charge **per token** (input and output length).
- Many API providers charge **per API call**.
- Other computational steps vary depending on how you pay for server capacity.
- Example per-step costs: LLM tokens about **0.004 cents**; each web search API call about **1.6 cents**; other steps (more tokens, API call, PDF-to-text, final-essay tokens) each have their own cost.
- Use the numbers to find cheaper components or cheaper LLMs and see where the biggest savings are.

### 17.4 Takeaway
- Benchmarking is clarifying and can show that some components **aren't worth worrying about** because they contribute little to cost or latency.
- When cost or latency becomes an issue, **measure each step** to decide what to optimize.

---

## 18. Development Process Summary

### 18.1 Two major activities
| Activity | Description |
|---|---|
| **Building** | Writing software and code to improve the system |
| **Analysis** | Deciding where to focus build effort next (sometimes doesn't feel like progress, but is equally important), including error analysis |

### 18.2 Typical maturity progression
| Stage | What you do |
|---|---|
| 1. Early | Quickly build an end-to-end (even quick-and-dirty) system; examine final outputs and read traces for a gut sense of which components to improve; tune components or the end-to-end system |
| 2. Maturing | Build evals with a small dataset (10-20 examples) to compute end-to-end metrics, for a more refined view of improvements |
| 3. More mature | Disciplined **error analysis**: count how often each component produced subpar output, for more focused decisions and ideas |
| 4. Mature | **Component-level evals** for more efficient component-level improvement |

```mermaid
flowchart TD
  A[End-to-end tuning] --> B[Error analysis] --> C[Improve a component] --> D[Component-level evals]
  D --> A
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class A,B,C,D step
```

- The process is **not linear**: you bounce back and forth between tuning end to end, analysis, improving a component, and tuning component evals.
- **Common mistake of less experienced teams:** too much time building, too little on error analysis and evals. More analysis helps focus build time.

### 18.3 Tools
- Many tools help with **monitoring traces, logging runtime, and computing costs**; they can be helpful and work well (several DeepLearning.AI short-course partners offer them).
- Most agentic workflows are quite custom, so Ng also builds **custom evals** fitted to the application and the issues seen.

### 18.4 Closing
- Implementing even a fraction of these ideas puts you well ahead of the vast majority of developers.

---

## 19. Conclusion

- Covered: applications newly possible with agentic AI; reflection; tool use (including code execution); evals and error analysis with a disciplined build-and-analyze process; planning and multi-agent systems (more powerful, sometimes harder to control and predict).
- Ng considers the evals and error analysis material among the most useful for continued building.
- Job interviews often assess these skills, which can open professional opportunities.
- Use the skills responsibly and build.

---

## 20. Environment Setup

### Steps
1. Download the lab: open the lesson with the code, then in the embedded Jupyter Notebook choose **File > Open**.
2. Download the notebook **and all dependencies** (helper scripts, config files, data files).
3. Install Python 3.10+.
4. (Recommended) Create and activate a virtual environment.
5. Create `requirements.txt` with the content below.
6. Install all required libraries.
7. (Optional) Link the environment to your IDE or Jupyter.

### requirements.txt
```text
# === Agent + LLM Tools ===
aisuite==0.1.11
anthropic
docstring-parser
markdown
mistralai
openai
qrcode
tavily-python>=0.7.12
textstat
vertexai

# === Web Framework + API ===
fastapi
pydantic
pydantic[email]
python-dotenv
python-multipart
requests
sqlalchemy
uvicorn

# === Notebook Experience ===
ipywidgets
jupyter_server
nbclassic
notebook

# === Data Analysis / Display (Optional Enhancements) ===
duckdb
matplotlib
pandas
seaborn
tabulate
tinydb

# === Machine Learning / NLP (Optional Enhancements) ===
jinja2
psycopg2-binary
scikit-learn
Wikipedia
```

---

## 21. Resources

### Hands-on practice
- Research Agent app (about 1 h).
- Chart Generation lab.
- Improving SQL Generation with Reflection lab.
- Turning functions into tools lab.
- Email Assistant Workflow lab.
- Adding a component-level eval to the research workflow lab.
- Customer Service Agent lab.
- Market Research Team lab.

### DeepLearning.AI community forum
| Purpose | Details |
|---|---|
| Get support | Course content, assignments, technical issues; community and mentors help |
| Collaborate and share | Ideas, projects, connect with other AI learners |
| Stay updated | New courses, events, DeepLearning.AI news |

- Intended as a welcoming, supportive space.
- New users: account creation link. Members: forum login link. Posting help: 1-minute video on starting a new topic. (All on the course page.)