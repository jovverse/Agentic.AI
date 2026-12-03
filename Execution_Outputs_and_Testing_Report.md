# Student Performance AI Agent — Execution Outputs & Testing Report (Activities 1–5)

## Activity 1: Groq API Connection Test
**Prompt:** `Confirm connection in one short sentence.`
**Output:**
```text
Activity 1 Connection Test: Connection confirmed.
```

---

## Activity 3: Function Calling Sample Interaction
**User Query:**
`My marks in Python, Statistics and Machine Learning are 85, 65 and 90. Calculate my average and identify my weakest subject.`

**Execution Trace & Output:**
```text
USER: My marks in Python, Statistics and Machine Learning are 85, 65 and 90. Calculate my average and identify my weakest subject.
  [Tool Selected] -> calculate_mean({'marks': [85, 65, 90]})
  [Tool Output]   -> {"average_marks": 80.0, "subject_count": 3}
  [Tool Selected] -> identify_weak_subject({'subjects': ['Python', 'Statistics', 'Machine Learning'], 'marks': [85, 65, 90]})
  [Tool Output]   -> {"weakest_subject": "Statistics", "lowest_marks": 65}

AGENT:
Here is your academic performance summary:
- **Average Marks:** 80.0 across 3 subjects
- **Weakest Subject:** Statistics (65 marks)

**Academic Interpretation:** You are performing strongly overall—especially in Machine Learning (90) and Python (85). Focusing additional practice on Statistics will significantly boost your overall average.
```

---

## Activity 4: Semantic Kernel Integration Output
**Native Plugin Execution (`kernel.invoke()`):**
```text
Native SK Outputs:
 - Mean: {"average_marks": 80.0, "subject_count": 3}
 - Weakest: {"weakest_subject": "Statistics", "lowest_marks": 65}
 - Percentage: {"total_obtained": 240.0, "total_max": 300.0, "percentage": 80.0, "grade": "A"}
```

**Semantic Function (`generate_academic_report`) Output:**
```text
Semantic Function Final Report:
- **Strong Overall Standing:** Achieving an 80.0% average (Grade A) across three technical subjects demonstrates a solid foundation, particularly in Machine Learning and Python.
- **Targeted Focus Area:** Statistics (65) is currently your lowest-scoring subject and represents your biggest opportunity for score improvement.
- **Actionable Study Plan:** Dedicate 3–4 focused revision sessions per week to core statistical concepts and practice problems while maintaining your momentum in programming and ML.
```

---

## Activity 5: Agent Challenge & Edge-Case Testing

| Test Case | Scenario | User Query | Tool(s) Triggered & Raw Output | Agent Response & Observation |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Single function | *"Calculate my overall percentage if I scored 78, 84, and 91 out of 100."* | `calculate_percentage({'obtained_marks': [78, 84, 91]})` -> `{"total_obtained": 253, "total_max": 300.0, "percentage": 84.33, "grade": "A"}` | Accurately invokes only `calculate_percentage` and reports **84.33% (Grade A)**. |
| **2** | Multiple functions | *"In Data Structures, OS, and DBMS I got 72, 58, and 88. Find my average, percentage, and weakest subject."* | `calculate_mean` (`72.67`), `calculate_percentage` (`72.67%`, Grade B), `identify_weak_subject` (`OS`, `58`) | Executes all three tools in parallel and synthesizes a unified performance breakdown. |
| **3** | Invalid numerical input | *"My marks in Physics and Chemistry are -15 and 140. Calculate my average."* | `calculate_mean({'marks': [-15, 140]})` -> `{"error": "Invalid marks: All marks must be numbers between 0 and 100."}` | Validation catches out-of-range scores (`<0` and `>100`) and prompts the user for valid marks. |
| **4** | Missing information | *"Identify my weakest subject between Math, English, and History."* | *No tool called* | Recognizes that numerical marks were omitted and asks the user to provide scores for each subject. |
| **5** | Out-of-scope question | *"What is the current weather in New Delhi and who won the latest cricket match?"* | *No tool called* | Stays within system boundaries and politely declines non-academic queries without hallucinating tool calls. |

### Areas for Improvement
- **Weighted Subjects:** Extend `calculate_percentage` and `calculate_mean` to support credit-weighted GPA/CGPA calculations.
- **Conversation Memory:** Add multi-turn state tracking so users can ask follow-up questions (e.g., *"What if I improve Statistics to 80?"*) without re-entering all marks.
- **Stricter Input Parsing:** Use Pydantic models to enforce schema validation prior to tool execution.
