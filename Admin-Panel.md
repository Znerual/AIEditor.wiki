### Overview

Eddy includes an admin panel that allows users with administrator privileges to manage various aspects of the system, including:

-   **User Management:** View, delete users, and grant or revoke admin rights.
-   **Document Management:** View all documents, including their metadata (title, owner, creation date, etc.), collaborators, and size. Delete documents.
-   **File Content Management:** View details of uploaded files (filepath, size, type, last modified, creation date, and content hashes). Delete file content.
-   **File Embedding Management:** View file embeddings and their associated sequences. Delete file embeddings.
-   **Usage Metrics:** View usage metrics for all models per user and globally.

### Access Control

-   The admin panel is accessible only to users with the `is_admin` flag set to `true` in the `User` model.
-   The `Auth.rest_admin_auth_required` decorator is used to protect all admin API endpoints.
-   The frontend checks the user's admin status and only renders the admin panel link if the user is an admin.

### Implementation Details

-   **Frontend:** The `AdminPanel` component in `src/components/Admin/AdminPanel.js` provides the user interface for the admin panel. It uses `react-router-dom` to create routes for different admin sections (e.g., `/admin/users`, `/admin/documents`).
-   **Backend:** The `routes.py` file defines the API endpoints for the admin panel under the `/api/admin` prefix.
-   **Data Fetching:** The frontend components use `fetch` to make API requests to the backend, passing the JWT in the `Authorization` header for authentication.

### User Management

-   **View Users:** The `/api/admin/users` endpoint returns a list of all users, including their ID, email, admin status, and last login time.
-   **Delete User:** The `/api/admin/users/<int:user_id>` endpoint (DELETE method) deletes a user and all their associated documents.
-   **Make Admin:** The `/api/admin/users/<int:user_id>/make-admin` endpoint (PATCH method) grants admin rights to a user.
-   **Remove Admin:** The `/api/admin/users/<int:user_id>/remove-admin` endpoint (PATCH method) revokes admin rights from a user.

### Document Management

-   **View Documents:** The `/api/admin/documents` endpoint returns a list of all documents, including their metadata, collaborators, and size.
-   **Delete Document:** The `/api/admin/documents/<string:document_id>` endpoint (DELETE method) deletes a document.
-   **View Document:** The `/api/admin/documents/<string:document_id>` endpoint (GET method) retrieves a specific document by ID.

### File Content Management

-   **View File Contents:** The `/api/admin/file_contents` endpoint returns a list of all `FileContent` entries, including their details.
-   **View File Content:** The `/api/admin/file_contents/<int:file_content_id>` endpoint (GET method) retrieves a specific `FileContent` entry by ID.
-   **Delete File Content:** The `/api/admin/file_contents/<int:file_content_id>` endpoint (DELETE method) deletes a `FileContent` entry.

### File Embedding Management

-   **View File Embeddings:** The `/api/admin/file_embeddings` endpoint returns a list of all `FileEmbedding` entries.
-   **View File Embedding:** The `/api/admin/file_embeddings/<int:file_embedding_id>` endpoint (GET method) retrieves a specific `FileEmbedding` entry, including its associated `SequenceEmbedding` entries.
-   **Delete File Embedding:** The `/api/admin/file_embeddings/<int:file_embedding_id>` endpoint (DELETE method) deletes a `FileEmbedding` entry.
-   **View Sequences:** The `/api/admin/file_embeddings/<int:file_embedding_id>/sequences` endpoint (GET method) retrieves the `SequenceEmbedding` entries for a specific `FileEmbedding`.
-   **View Sequence Embedding:** The `/api/admin/file_embeddings/<int:file_embedding_id>/sequences/<int:sequence_embedding_id>` endpoint (GET method) retrieves a specific `SequenceEmbedding` entry.

### Usage Metrics

The `LLMManager` tracks usage metrics for each LLM model, including:

-   Total input tokens
-   Total output tokens
-   Number of requests
-   Last updated timestamp
-   Per-minute usage (input and output tokens)
-   Daily usage (input and output tokens)

These metrics are stored globally and per user. The admin panel can access these metrics through the `LLMManager.get_usage_metrics` and `LLMManager.get_detailed_usage_metrics` methods.

---