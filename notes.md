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
9. [Example Project: Research Agent](#9-example-project-research-agent)
10. [Evaluation (Evals) and Error Analysis](#10-evaluation-evals-and-error-analysis)
11. [Environment Setup](#11-environment-setup)
12. [Resources](#12-resources)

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
| Tools | Calls hard-coded by engineer | LLM chooses, from mostly predefined tools | LLM decides; may write new functions/tools and execute them |
| Where autonomy lies | Mostly in the generated text | Some decisions | Many decisions |
| Control | More controllable | In between | Less controllable, more unpredictable |
| Maturity | Very valuable, widely used in businesses today | - | Being worked on; active research |

- The research agent in section 9 is a relatively complex, highly autonomous example.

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

### Modularity
| What to swap or add | Options |
|---|---|
| Web search engine | Google (e.g. via Serper), Bing, DuckDuckGo, Tavily, You.com; many are designed for LLM use |
| Search type | News search, e.g. latest black hole breakthroughs |
| LLM / provider | Different model per step, keeping whichever performs best |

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

---

## 6. Building Blocks

| Category | Block | Use |
|---|---|---|
| AI models | LLMs | Generate text, extract information, decide what to call |
| | Large multimodal models | Process images or audio |
| | Specialized models | PDF-to-text, text-to-speech, image analysis |
| Software tools | APIs | Web search, real-time weather, email, calendar |
| | Retrieval | Database queries; RAG (retrieval-augmented generation): find the most relevant text in a large text database |
| | Code execution | LLM writes code and runs it on your computer |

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

- Reflection is detailed in the next section.

### Tool use
| Request / need | Tool |
|---|---|
| Best coffee maker according to reviewers | Web search |
| Compound interest on a $100 investment | Code execution |
| Math, data analysis | Computation tools |
| Gather information | Web fetch, databases |
| Productivity | Email, calendar |
| Media | Image processing and more |

- The LLM decides which functions to call.

### Planning
- Example from the **HuggingGPT** paper: generate an image of a girl reading a book in the same pose as a boy in a given image, then describe the new image by voice.

```mermaid
flowchart TD
  A[Boy image] --> B[Pose detection] --> C["Pose-to-image (girl)"] --> D[Image-to-text] --> E[Text-to-speech]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class B tool
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class C,D step
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class E output
```

- The LLM, not the developer, decides the sequence of API calls.
- Can give delightful results.

### Multi-agent collaboration
- Like a manager hiring a team with different roles.

| Example | Agents |
|---|---|
| ChatDev (framework by Chen Qian and collaborators): virtual software company doing software development tasks | CEO, programmer, tester, designer, etc. |
| Marketing brochure | Researcher -> Marketer -> Editor |

```mermaid
flowchart TD
  A[Brief] --> B[Researcher: online research] --> C[Marketer: write text] --> D[Editor: polish] --> E[Brochure]
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef tool fill:#dcf5dc,stroke:#43a047,color:#1f2937
  class B tool
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class C,D step
  classDef output fill:#ffe5c2,stroke:#ef8a17,color:#1f2937
  class E output
```

- Research shows better outcomes on many complex tasks, e.g. writing biographies and choosing chess moves.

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
- Read prompts written by others, e.g. inside well-built open-source software.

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

## 9. Example Project: Research Agent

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

---

## 10. Evaluation (Evals) and Error Analysis

- A disciplined eval process is one of the biggest predictors of building agentic workflows well.
- Measure the gain of a change before keeping it (reflection adds a step and slows the system slightly); evals also guide prompt tuning.

### Process
```mermaid
flowchart TD
  A[Build first] --> B[Read many outputs] --> C[Spot failures] --> D[Add eval] --> E[Improve system]
  E --> B
  classDef input fill:#ffe0e0,stroke:#d9534f,color:#1f2937
  class A input
  classDef step fill:#dbeafe,stroke:#3b82f6,color:#1f2937
  class B,C,D,E step
```
- Problems are very hard to anticipate, so examine outputs before designing evals.

### Eval levels and error analysis
| Technique | What it examines |
|---|---|
| End-to-end eval | Output quality of the entire agent |
| Component-level eval | Output quality of a single step |
| Error analysis | Reading intermediate outputs (**traces**) of every step to find improvement opportunities |

- End-to-end and component-level evals drive different parts of development.

### Objective vs subjective
| | Objective (yes/no) | Subjective (free text, images) |
|---|---|---|
| Evaluator | Code | LLM-as-a-judge, preferably with a rubric |
| Needs | Rules or ground truth examples | Rubric design and tuning for calibration |
| Effort | Usually easier to manage | More tuning |
| Example | Competitor mentioned? SQL answer correct? | Essay or plot quality |

### Objective: competitor mentions
- Order-inquiry agent says things like "we're much better than our competitor, CompCo" or "Unlike RivalCo, we make returns easy".
- Businesses may not want this because it creates awkward situations.
- Eval: code searches outputs for a named list (CompCo, RivalCo, the other co).
- Metric: responses mentioning a competitor / total responses.

### Objective: SQL queries with reflection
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

### Subjective: essay scoring
```
Prompt: "Assign the following essay a quality score from 1 (worst) to 5 (best): {essay}"
```
(`{essay}` = the generated essay inserted into the prompt)

| Report topic | Judge score |
|---|---|
| Recent developments in black hole science | 3 |
| Using robots to harvest fruit | 4 |

- Scores should rise as the agent improves.
- Caveat: LLMs are not very good at 1-5 ratings. Ng rarely uses this; some use it as a first cut. Rubric grading (below) is more consistent.

### Subjective: which plot is better?
**Approach A: pairwise comparison with LLM-as-a-judge (not recommended)**
- Give a multimodal LLM both plots and ask which is better; adding criteria (clarity, appearance) is possible.

| Known issue | Detail |
|---|---|
| Poor answers | Often not very good |
| Prompt sensitivity | Depends on exact judge wording |
| Weak agreement | Ranking may not match human experts |
| Position bias | Many LLMs favor the first option (some the second) |

**Approach B: rubric grading of one image at a time (more consistent)**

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