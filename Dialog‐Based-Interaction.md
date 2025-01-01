### Overview

Eddy's dialog-based interaction feature allows users to communicate with the AI using natural language through a chat interface. This enables users to give instructions, ask questions, and receive feedback in a conversational manner.

### How it Works

1. **User Input:** The user types a message into the chat window.
2. **Message Handling:** The `SocketManager` receives the message and forwards it to the `DialogManager`.
3. **Action Plan Generation:** The `DialogManager` uses the `ActionPlanManager` to create an action plan based on the user's message, the dialog history, the current document content, and any relevant content from selected files.
    -   The action plan consists of a sequence of find, edit, and format actions.
    -   **Find Actions:** Locate specific text within the document.
    -   **Edit Actions:** Insert, delete, or replace text.
    -   **Format Actions:** Apply formatting changes (e.g., bold, italic, headings, lists).
4. **Action Plan Validation and Fixing:** The `ActionPlanManager` validates the action plan, ensuring that:
    -   Variable names are unique and used consistently.
    -   Find actions correctly locate the intended text (using fuzzy matching if necessary).
    -   Edit and format actions reference valid variables from find actions.
    -   If problems are found, the `ActionPlanManager` attempts to fix them using the `fix_planning_model`.
5. **Action Refinement:** The `ActionManager` refines the actions in the plan. This involves adjusting the start and end positions of actions to ensure they align perfectly with the user's intent.
6. **Action Evaluation:** The `ResponseEvaluator` evaluates the refined action plan.
    -   It determines whether the plan should be applied or rejected based on its alignment with the user's request, safety, and consistency.
    -   The evaluator uses an evaluation model to generate a decision and an explanation.
7. **Action Execution:** If the action plan is approved, the `DialogManager` executes the actions in the plan.
8. **Response Generation:** The `DialogManager` generates a response to the user, which may include:
    -   A summary of the actions taken.
    -   An explanation of the reasoning behind the actions.
    -   Suggestions for further actions.
9. **Chat History Update:** The `DialogHistoryManager` stores the user message, the action plan, the executed actions, and the AI's response in the dialog history.

### Key Components

-   **`DialogManager`:** Orchestrates the entire process.
-   **`ActionPlanManager`:** Creates, validates, and fixes action plans.
-   **`ActionManager`:** Refines actions.
-   **`ResponseEvaluator`:** Evaluates and approves or rejects action plans.
-   **`DialogHistoryManager`:** Manages the dialog history.
-   **`LLMManager`:** Provides access to the language models used for action plan generation, refinement, and evaluation.

### Example

**User Message:** "Please make the title bold and center-aligned."

**Action Plan:**

```json
{
  "find_actions": [
    {
      "find_action_variable_name": "title_start",
      "find_action_text": "Document Title"
    },
    {
      "find_action_variable_name": "title_end",
      "find_action_text": "\n"
    }
  ],
  "edit_actions": [],
  "format_actions": [
    {
      "action_type": "make_bold_formatting",
      "position_variable_name": "title_start",
      "selection_length": 13,
      "format_parameter": null,
      "action_explanation": "Make the text between title_start and title_end bold."
    },
    {
      "action_type": "center_align_formatting",
      "position_variable_name": "title_start",
      "selection_length": 13,
      "format_parameter": null,
      "action_explanation": "Center align the text between title_start and title_end."
    }
  ]
}
```

---

