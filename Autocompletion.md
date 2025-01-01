## Autocompletion

### Overview

Eddy's autocompletion feature is designed to enhance writing productivity by suggesting relevant completions as the user types. It leverages a combination of techniques, including:

-   **Retrieval Augmented Generation (RAG):** Eddy searches a knowledge base of user-uploaded documents and previously edited documents to find relevant information that can inform the autocompletion suggestions.
-   **Caching:** To improve performance, Eddy caches frequently used embeddings and search results.
-   **Large Language Models (LLMs):** Eddy uses advanced language models like Gemini to generate the final autocompletion suggestions.

### How Autocompletion Works

1. **Content Window:** As the user types, Eddy extracts a "window" of text around the cursor position. This window provides the immediate context for the autocompletion.
2. **Similarity Search:** If the content within the window or the cursor's position has changed significantly since the last search, Eddy performs a similarity search using embeddings.
    -   The `EmbeddingManager` creates an embedding for the current window of text.
    -   It then compares this embedding to the embeddings of user-selected content (documents and files).
    -   The most similar sequences from the selected content are retrieved.
3. **Prompt Generation:** A prompt is constructed that includes:
    -   The relevant sequences found in the similarity search.
    -   The current content window.
    -   Instructions for the LLM to generate completion suggestions.
4. **LLM Completion:** The prompt is sent to a fast language model. The model generates a list of possible completions.
5. **Suggestion Display:** The suggestions are displayed to the user in the editor interface. The user can then select a suggestion to insert it into the document.

### Caching

Eddy employs a caching mechanism to optimize performance.

-   **Cache Triggers:** A new similarity search is triggered when:
    -   The user's content selection changes.
    -   The content window shifts significantly (e.g., the cursor moves to a new paragraph).
    -   The content within the overlapping region of the window changes substantially.
-   **Cache Structure:** The `AutocompleteManager` maintains a cache (`last_search_cache`) that stores the context of the last search for each user. This includes:
    -   `window_text`: The text window used for the search.
    -   `cursor_relative_pos`: The cursor position relative to the start of the window.
    -   `sequences`: The relevant sequences found during the search.
    -   `window_start`: The starting position of the window in the document.

### Configuration

-   **`content_change_ratio_threshold`:** The minimum percentage of characters changed within the overlapping region of the window to trigger a new search.
-   **`window_change_ratio_threshold`:** The minimum percentage of window shift to trigger a new search.
-   **`window_size`:** The size of the content window around the cursor.

---