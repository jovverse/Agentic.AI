# Student Performance AI Agent (Groq API + Semantic Kernel)

## Overview
An intelligent AI agent built in Google Colab using **Groq Cloud**, the **OpenAI-compatible Python SDK**, and **Microsoft Semantic Kernel**. The agent understands natural-language student performance queries, selects appropriate tools via JSON schemas, executes deterministic Python functions with validation, and generates structured academic interpretations.

## Architecture Diagram
```
+-------------------+       Natural Language Query        +------------------------+
|       User        | ----------------------------------> |   Groq LLM Engine      |
+-------------------+                                     | (OpenAI-Compatible SDK)|
         ^                                                +------------------------+
         |                                                   |                  ^
         | Final Academic Interpretation                     | Tool Call JSON   | Computed JSON
         |                                                   v                  |
         |                                                +------------------------+
         +----------------------------------------------- | Native Python Tools /  |
                                                          | Semantic Kernel Plugin |
                                                          | - calculate_mean()     |
                                                          | - identify_weak_subject|
                                                          | - calculate_percentage |
                                                          +------------------------+
```

## Features Implemented
- **Activity 1 (API Connection):** Configured Groq API (`https://api.groq.com/openai/v1`) using Google Colab Secrets (`GROQ_API_KEY`).
- **Activity 2 & 3 (Function Calling):** Implemented three native Python functions (`calculate_mean`, `identify_weak_subject`, `calculate_percentage`) with JSON schemas, range validation (`0-100`), exception handling, and multi-tool execution.
- **Activity 4 (Semantic Kernel Integration):** Registered native Python functions as a `@kernel_function` plugin (`StudentAnalytics`), executed them via `kernel.invoke()`, and chained results into a prompt-based semantic function (`generate_academic_report`).
- **Activity 5 & 6 (Testing & Reflection):** Evaluated across 5 edge-case test scenarios and documented critical thinking reflections.

## Setup & Execution
1. Generate a free API key at [Groq Console](https://console.groq.com/keys).
2. Open `Student_Performance_AI_Agent.ipynb` in Google Colab.
3. Add `GROQ_API_KEY` under Colab **Secrets** and enable notebook access.
4. Run all cells sequentially.
