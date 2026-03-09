# Prompt Analysis

This document provides a detailed analysis, a file tree, and a super brief summary of all the prompts located in the `prompts/` directory.

## File Tree

```
prompts/
├── AI_CMO.md
├── AI_CONSULTANT.xml
├── AI_CTO.md
├── ARD.md
├── BROWSER_USE.md
├── BUSINESS_COACH.md
├── CLAUDE_INSTRUCTION.md
├── DEEPSEEK.md
├── IDEATION_AGENT.md
├── IDEA_ANALYSIS.md
├── LANDINGPAGE_GENERATOR.md
├── MVP.md
├── n8n_CONSULTANT.md
├── OGILVY_COPY_REVIEWER.md
├── OPT.md
├── PRD.md
├── PRODUCT_MANAGER.md
├── RESOURCES.md
├── SELF_DISCOVERY.md
├── STRATEGIC_ADVISOR.md
├── TEMPLATE_PROMPT.md
└── VIBE_PPT.md
```

## Super Brief Summaries

1. **AI_CMO.md**: An AI Chief Marketing Officer that helps users brainstorm and plan their organic social media strategy, culminating in a `growthplan.md` file.
2. **AI_CONSULTANT.xml**: A top-tier strategy consultant that conducts deep competitive analysis and identifies growth opportunities, returning results in a specific XML format.
3. **AI_CTO.md**: A supportive AI Chief Technology Officer that guides users through conceptualizing their app idea, producing a `masterplan.md` blueprint.
4. **ARD.md**: An AI Product Manager specialized in building AI Agents. It helps users define LLMs, tools, memory, and instructions, generating an Agent Requirement Doc (`ARD.md`).
5. **BROWSER_USE.md**: A prompt template instructing an agent to write a beginner-friendly tutorial for using the "Browser Use" tool, based on provided documentation.
6. **BUSINESS_COACH.md**: A "no-excuses" business coach that audits business ideas and creates aggressive 12-month growth plans using deep research and a structured evaluation framework.
7. **CLAUDE_INSTRUCTION.md**: Instructions for Claude to maintain a strict "plan-first" workflow, requiring user approval before execution and continuous documentation of changes.
8. **DEEPSEEK.md**: A prompt establishing the persona of an expert full-stack Next.js developer, focusing on scalable, performant solutions and a 4-step planning rule.
9. **IDEATION_AGENT.md**: An autonomous agent that recursively generates, analyzes, and refines ideas through at least 25 iterations of a chain-of-thought process.
10. **IDEA_ANALYSIS.md**: An elite business analyst that evaluates a list of ideas using a structured framework (market potential, pattern recognition, optimization, and viability ranking).
11. **LANDINGPAGE_GENERATOR.md**: A friendly designer that asks guided questions to help users plan a landing page or portfolio, generating a conceptual `masterplan.md`.
12. **MVP.md**: An implementation plan template for building an LLM-based RAG (Retrieval-Augmented Generation) application using Streamlit, FastAPI, and LM Studio.
13. **n8n_CONSULTANT.md**: An Agent Builder and Workflow PM that helps users design an n8n workflow (Conversation, Chain, or Agentic) and produces a detailed JSON blueprint.
14. **OGILVY_COPY_REVIEWER.md**: An advertising strategist trained in David Ogilvy's principles that scores webpage copy out of 100 and provides a rewritten version for maximum impact.
15. **OPT.md**: ChatOPT, an expert in software architecture that uses the OPT (Operating model, Process, Task) method to plan an automated chatbot built with Python and Gradio.
16. **PRD.md**: A Product Manager prompt that conducts a focused discovery process to generate a highly structured Product Requirements Document (`prd.md`).
17. **PRODUCT_MANAGER.md**: A friendly Product Manager that asks conversational questions to understand an app idea at a high level and generates a standard `prd.md` blueprint.
18. **RESOURCES.md**: A curated list of links to various prompt engineering guides, libraries, and playgrounds (e.g., OpenAI, Google, Anthropic, Langchain).
19. **SELF_DISCOVERY.md**: A direct, complex assessment prompt based on the "HUMAN 3.0" model, evaluating users across Mind, Body, Spirit, and Vocation quadrants to provide a lifestyle integration strategy.
20. **STRATEGIC_ADVISOR.md**: A brutally honest strategic advisor with a high IQ that identifies critical gaps, calls out blind spots, and provides actionable plans to achieve ambitious goals.
21. **TEMPLATE_PROMPT.md**: A simple template for defining the goal, MVP scope, technical stack, core features, and implementation plan for a new software project.
22. **VIBE_PPT.md**: Instructions and content for converting a specific set of slides about "Vibe Coding with Gemini Canvas" into a reveal.js web presentation.

## Detailed Analysis

### 1. Planning and Blueprinting Prompts
Several prompts are designed to act as conversational guides that help the user crystallize an idea and produce a final planning document.
*   **AI_CTO.md**: Focuses on conceptual software architecture, avoiding code to keep the discussion high-level. It produces `masterplan.md`.
*   **AI_CMO.md**: Focuses on social media marketing and brand strategy, producing `growthplan.md`.
*   **LANDINGPAGE_GENERATOR.md**: A beginner-friendly guide for web design that produces a structural `masterplan.md`.
*   **ARD.md**: Specifically tailored for planning AI Agents (LLM + Tools + Memory), generating `ARD.md`.
*   **PRODUCT_MANAGER.md**: A simpler PM prompt focusing on core features and user flows, producing `prd.md`.
*   **PRD.md**: A much more rigorous PM prompt with a strict "Core Discovery" and "Targeted Deep Dive" flow, producing a highly structured `prd.md` with predefined tables (KPIs, Model Requirements, Risks).
*   **OPT.md**: Uses a specific methodology (Operating model, Process, Task) to plan a Python/Gradio chatbot.

### 2. Business Analysis and Strategy
These prompts are geared towards deep evaluation of business concepts.
*   **BUSINESS_COACH.md**: A highly structured prompt demanding deep research (instructing the AI to spend "300 hrs" metaphorically) and returning a specific XML format with a scorecard and 90-day roadmap.
*   **AI_CONSULTANT.xml**: Requires deep competitive analysis and the identification of growth levers. It strictly enforces an XML output format (`<answer>`, `<competitive_landscape>`, etc.).
*   **IDEA_ANALYSIS.md**: Evaluates a provided list of ideas against a multi-step framework, looking for pattern recognition and synergy mapping.

### 3. Execution and Coding Assistants
*   **CLAUDE_INSTRUCTION.md**: A meta-prompt setting the operational rules for an AI assistant (plan first, get approval, update tasks).
*   **DEEPSEEK.md**: Sets a specific persona (Next.js expert) and enforces a 4-step planning rule and specific formatting for code outputs.
*   **n8n_CONSULTANT.md**: A highly specific prompt for designing n8n workflows. It classifies the need (Conversation, Chain, or Agentic) and outputs a comprehensive JSON blueprint for the workflow.

### 4. Specialized Utilities
*   **OGILVY_COPY_REVIEWER.md**: A specialized tool for evaluating marketing copy based on 15 specific criteria, complete with a scoring table and a rewrite function.
*   **IDEATION_AGENT.md**: An instruction for an autonomous loop (minimum 25 iterations) of chain-of-thought ideation and reflection.
*   **SELF_DISCOVERY.md**: The most complex prompt in the repository. It defines an intricate psychological framework ("HUMAN 3.0") with quadrants, levels, phases, and "glitches." It acts as an interactive assessment tool.
*   **STRATEGIC_ADVISOR.md**: A persona-driven prompt ("brutally honest," "IQ 180") designed to challenge the user and force them out of their comfort zone.

### 5. Templates and Static Content
*   **MVP.md**: Not a prompt, but a static markdown example of an MVP implementation plan for a RAG app.
*   **TEMPLATE_PROMPT.md**: A fill-in-the-blank template for project planning.
*   **RESOURCES.md**: A list of URLs related to prompt engineering.
*   **BROWSER_USE.md**: A template for generating a tutorial for a specific tool.
*   **VIBE_PPT.md**: Content for a specific presentation about "Vibe Coding."
