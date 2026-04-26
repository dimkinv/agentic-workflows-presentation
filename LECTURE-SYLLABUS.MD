# AI Tools for Data Analysts — 1 Hour Session Syllabus

## Session Objective

Provide a practical introduction to AI tools for data analysts, focusing on how large language models (LLMs) work, how they are used in real workflows, and how to apply them effectively and safely.

---

## 1. Introduction to LLMs (10 minutes)

### Topics

* What is a Large Language Model (LLM)
* How LLMs generate outputs (pattern prediction, not true understanding)
* Reasoning vs non-reasoning models
* Reasoning effort: tradeoffs between accuracy, latency, and cost

### Key Takeaways

* LLMs are probabilistic systems
* More reasoning ≠ always better

---

## 2. AI Use Cases for Data Analysts (10 minutes)

### Topics

* SQL query generation and optimization
* Data cleaning and transformation
* Exploratory Data Analysis (EDA) summaries
* Explaining queries and dashboards
* Documentation generation

### Example Scenarios

* "Explain this SQL query"
* "Generate aggregation by category and month"

### Key Takeaways

* AI accelerates common analyst workflows
* It is a co-pilot, not a replacement

---

## 3. Prompting Fundamentals (10 minutes)

### Topics

* Structure of a good prompt:

  * Task
  * Context
  * Output format
* Common mistakes in prompting
* Few-shot prompting (examples)
* Structured outputs (tables, JSON)

### Key Takeaways

* Prompt quality directly impacts output quality
* Iteration is part of the workflow

---

## 4. AI Tooling Ecosystem (10 minutes)

### Categories

#### 1. Interfaces

* Chat-based tools
* IDE integrations (e.g., GitHub Copilot)

#### 2. APIs

* Programmatic access to models
* Embedding AI into pipelines

#### 3. Tool Calling / MCP / Skills

* Connecting models to external tools
* Extending capabilities beyond text generation

### Key Takeaways

* Tools differ mainly by how you interact with the model
* Integration level defines power and flexibility

---

## 5. Connecting AI to Data (RAG) (8 minutes)

### Topics

* Limitations of standalone LLMs
* Retrieval-Augmented Generation (RAG)
* Basic flow:

  * Retrieve relevant data
  * Inject into prompt
  * Generate answer

### Key Takeaways

* RAG enables working with private or dynamic data
* Essential for real-world applications

---

## 6. Agents Overview (5 minutes)

### Topics

* What are AI agents
* Components:

  * Planning
  * Tool usage
  * Iterative loops
* Examples (OpenClaw, Hermes)

### Key Takeaways

* Agents are powerful but still experimental
* Not always necessary for most use cases

---

## 7. Risks and Best Practices (7 minutes)

### Topics

* Hallucinations and incorrect outputs
* Validation strategies
* Data privacy considerations
* Cost and performance awareness

### Key Takeaways

* Always verify outputs
* Understand limitations before relying on AI

---

## Optional Follow-up Sessions

* Prompt Engineering Deep Dive
* Building RAG Systems
* AI Agents in Practice
* AI for SQL and Analytics Workflows

---

## Suggested Format

* Mix explanation with short live demos
* Encourage questions during transitions
* Focus on practical examples over theory
