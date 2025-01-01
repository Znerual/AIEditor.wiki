### Overview

Eddy supports real-time collaboration, allowing multiple users to edit the same document concurrently. Changes made by one user are instantly reflected on the screens of other collaborators. Currently however, this is still work-in-progress and not fully implemented.

### How it Works

1. **Socket.IO Connection:** When a user opens a document, a Socket.IO connection is established between the client and the server.
2. **Document Room:** The user joins a "room" specific to the document they are editing. This ensures that real-time updates are only sent to users working on the same document.
3. **User Presence:** The `SocketManager` keeps track of active users in each document room. When a user joins or leaves a room, an event is broadcast to all other users in the room, updating the list of active collaborators.
4. **Delta Synchronization:** Eddy uses the Quill rich text editor, which represents document changes as "Deltas." When a user makes a change:
    -   The client sends a `client_text_change` event to the server, containing the Delta representing the change.
    -   The `SocketManager` receives this event and broadcasts a `server_text_change` event to all other clients in the same document room.
    -   The other clients receive the Delta and apply it to their local copy of the document, ensuring that everyone sees the same content.
5. **Access Control:**
    -   Users can have different access levels to a document: "owner," "edit," or "read."
    -   Only users with "owner" or "edit" access can modify the document.
    -   The server enforces these access levels when processing `client_text_change` events.

### Implementation Details

-   **`SocketManager`:** Manages Socket.IO connections and handles real-time events.
    -   `handle_client_get_document`: Joins a user to a document room and sends the initial document content.
    -   `handle_client_text_change`: Processes text changes and broadcasts them to other users.
    -   `handle_client_leave_document`: Removes a user from a document room.
-   **`DocumentManager`:** Applies Deltas to the document content.
-   **`Auth`:** Manages user authentication and authorization, ensuring that only authorized users can access and modify documents.
-   **Session Management:** Flask's `session` object is used to store the document ID and the user's access rights for the current editing session.

### Example Scenario

1. User A and User B open the same document.
2. User A types "Hello" at the beginning of the document.
    -   The client sends a `client_text_change` event with a Delta representing the insertion of "Hello".
    -   The `SocketManager` receives the event and broadcasts a `server_text_change` event to User B.
    -   User B's client receives the Delta and applies it to the local document, so User B now sees "Hello" at the beginning of the document.
3. User B adds " world!" after "Hello".
    -   The client sends a `client_text_change` event with a Delta representing the insertion of " world!".
    -   The `SocketManager` broadcasts a `server_text_change` event to User A.
    -   User A's client receives the Delta and applies it, so User A now sees "Hello world!".

---
