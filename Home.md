# Eddy: AI Augmented Editor - Wiki

## Home

### Overview

Eddy is an innovative text editor that leverages the power of Artificial Intelligence to enhance the writing and editing experience. It's designed to be a collaborative tool, allowing multiple users to work on the same document in real-time, with the added benefit of AI-driven assistance.

**Key Features:**

-   **(WIP) Real-time Collaboration:** Multiple users can edit the same document simultaneously.
-   **AI-Powered Autocompletion:** Eddy uses advanced language models to suggest relevant completions as you type, based on the content of the document and user uploaded files.
-   **Context-Aware Editing:** The AI understands the context of your writing and can make suggestions for improving sentence structure, tone, and clarity.
-   **Document Structuring:** Eddy can analyze and suggest an outline for your document, making it easier to organize complex ideas.
-   **Content Selection:** Users can upload documents or select existing ones to give the AI additional context for the autocompletion and editing features.
-   **Dialog-Based Interaction:** Users can interact with Eddy through a chat interface, providing instructions and receiving feedback.
-   **Admin Panel:** Offers administrators the ability to manage users, documents, and other aspects of the system.
-   **Authentication:** Secure user authentication and authorization using JWT (JSON Web Tokens).
-   **File Uploads:** Users can upload files that Eddy will use as additional context for its AI features.

### How Eddy Works

Eddy's functionality is built upon a client-server architecture, primarily utilizing the following technologies:

-   **Backend:** Python (Flask)
-   **Frontend:** React
-   **Real-time Communication:** Socket.IO
-   **Database:** PostgreSQL
-   **AI Models:** Google's Gemini, (Untested support for: Anthropic's Claude, and Ollama for open-source models)

**Core Components:**

1. **Socket Manager:** Handles real-time communication between the client and server, including document updates, user presence, and AI suggestions.
2. **LLM Manager:** Manages interactions with various Language Model (LLM) providers (Gemini, Claude, Ollama).
3. **Autocomplete Manager:** Uses Retrieval Augmented Generation (RAG) and caching to provide intelligent autocompletion suggestions.
4. **Dialog Manager:** Processes user messages from the chat interface, generating action plans and coordinating with other components to execute them.
5. **Structure Manager:** Extracts and applies document structures to improve organization.
6. **Document Manager:** Handles document storage, retrieval, and modification using the Quill Delta format.
7. **Embedding Manager:** Generates and manages text embeddings for semantic search and similarity comparisons.
8. **Action Plan Manager:** Creates, validates, and fixes action plans for responding to user requests.
9. **Action Manager:** Refines and executes actions based on the generated action plan.
10. **Response Evaluator:** Evaluates the proposed actions and decides whether to apply or reject them.
11. **Dialog History Manager:** Tracks the conversation history between the user and the AI.
12. **File Processor:** Handles file uploads, text extraction, and manages the temporary file directory.

**Workflow:**

1. **User Interaction:** Users interact with Eddy through the editor interface and the chat window.
2. **Real-time Synchronization:** Changes made by users are synchronized in real-time using Socket.IO.
3. **AI Assistance:**
    -   **Autocompletion:** As users type, the Autocomplete Manager generates suggestions based on the current context and the user's selected content.
    -   **Dialog-Based Editing:** Users can send instructions to Eddy through the chat. The Dialog Manager processes these instructions, generates an action plan using the Action Plan Manager, and executes actions using the Action Manager.
4. **Document Structuring:** Users can upload a document or a description of the desired structure, and the Structure Manager will attempt to restructure the document accordingly.
5. **Collaboration:** Multiple users can work on the same document simultaneously, with changes reflected in real-time for all users.

### Navigation

-   [**Autocompletion**](Autocompletion)
-   [**Dialog-Based Interaction**](Dialog-Based-Interaction)
-   [**Document Structuring**](Document-Structuring)
-   [**Real-time Collaboration**](Real-time-Collaboration)
-   [**Configuration**](Configuration)
-   [**Authentication**](Authentication)
-   [**Admin Panel**](Admin-Panel)
-   [**File Uploads**](File-Uploads)

---