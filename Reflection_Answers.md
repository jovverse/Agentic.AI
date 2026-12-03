# Activity 6: Critical Thinking and Reflection

1. **How does your AI agent differ from a conventional chatbot?**
   A conventional chatbot relies solely on next-token prediction from static training data, making it prone to arithmetic errors and unable to execute external logic. This AI agent combines language understanding with deterministic tool execution—delegating exact calculations to Python functions and grounding its final response in verified outputs.

2. **How does the LLM identify the appropriate function?**
   During the API request, each function's JSON schema (`name`, `description`, and `parameters`) is passed to the model. The LLM matches the user's semantic intent and extracted values against these descriptions to generate a structured `tool_calls` JSON payload instead of plain text.

3. **Does the LLM execute Python functions directly?**
   No. The LLM never executes Python code directly or accesses the runtime environment. It only outputs a structured request specifying the function name and arguments; the Python orchestration loop parses that request, executes the function locally, and sends the result back to the LLM.

4. **What happens when an incorrect function is selected?**
   If the LLM selects an inappropriate function or passes mismatched arguments, input validation catches the error and returns a structured JSON error message, enabling the LLM to self-correct or ask the user for clarification.

5. **How does Semantic Kernel improve code reusability?**
   Semantic Kernel decouples business logic from specific LLM providers. Packaging Python functions into modular plugins (`@kernel_function`) and prompts into semantic functions allows the same components to be reused across different AI models and chained into automated pipelines without rewriting tool schemas.

6. **What is the difference between native and semantic functions?**
   - **Native functions** are deterministic code written in Python/C# (e.g., `calculate_mean`) that perform exact mathematical calculations, data validation, or API calls without an LLM.
   - **Semantic functions** are natural-language prompt templates (e.g., `generate_academic_report`) executed by an LLM to interpret, summarize, or generate human-readable insights from structured data.

7. **How can your agent be made more reliable?**
   Reliability can be enhanced by enforcing strict Pydantic schema validation, setting `temperature=0` for deterministic tool selection, adding automatic retry loops on validation failures, maintaining multi-turn conversation memory, and writing unit tests for all native functions.

8. **What limitations did you observe while using the free API?**
   Groq's free tier enforces rate limits (requests per minute and tokens per minute), which can trigger `429 Too Many Requests` errors during rapid multi-tool testing. Additionally, model IDs are periodically deprecated/updated on the platform, and smaller models can occasionally miss secondary tool calls in complex multi-part prompts without explicit system prompt guidance.
