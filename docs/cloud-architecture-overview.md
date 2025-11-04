# Cloud / System Architecture Overview

This monorepo contains a simple full-stack JavaScript application composed of:

- `packages/frontend`: React Single Page Application (SPA) running in the user's browser.
- `packages/backend`: Express.js API server (Node.js) handling HTTP requests.
- In-memory data store (volatile) inside the Express process (no external DB).
- Browser `localStorage` used for task persistence in the current MVP (no remote persistence).

The backend is currently optional for core MVP since persistence is client-side; it can evolve later to provide remote APIs. Below is a system context diagram showing the primary actors and data flows.

```mermaid
%% System Context Diagram (Simplified)
flowchart LR
    U[End User] --> BROWSER[Web Browser]
    BROWSER --> SPA[React SPA\n(packages/frontend)]
    SPA -->|CRUD Tasks| LOCAL[(Browser LocalStorage)]
    SPA -->|HTTP JSON| API[Express API\n(packages/backend)]
    API -->|Volatile Data| MEM[(In-Memory Store)]
    API -->|Responses| SPA

    %% Notes
    classDef external fill:#f5f5f5,stroke:#666,stroke-width:1px;
    class U,LOCAL external;
```

## Interaction Summary

- User interacts with the React SPA via the browser.
- SPA reads/writes tasks directly to `localStorage` for persistence (MVP).
- SPA may issue HTTP requests (JSON) to the Express API for future enhancements (e.g., server-side validation or multi-user features) — currently minimal.
- Express API keeps transient data in memory (lost on restart); no external database is provisioned.

## Deployment Considerations (Future)

When moving beyond MVP:
- Replace or augment localStorage with a remote database (e.g., Postgres, DynamoDB, etc.).
- Introduce authentication layer between SPA and API.
- Add caching (CDN/static asset serving) and logging/monitoring around the API.

For now, the architecture remains intentionally simple and entirely stateless across browser reloads (except for localStorage persistence).

## Sequence: Creating a TODO

The following sequence illustrates the end-to-end flow when a user creates a new task in the current MVP (local-only persistence). The API interaction is optional (dashed) for scenarios where future validation or server sync is added.

```mermaid
sequenceDiagram
    actor User as End User
    participant Browser as Web Browser (SPA Shell)
    participant React as React Component (TaskForm)
    participant Storage as localStorage
    participant API as Express API (optional)

    User->>Browser: Load application
    Browser->>React: Render TaskForm
    User->>React: Enter title, due date, priority
    React->>React: Validate inputs (title required, date format)
    alt Valid data
        React->>Storage: Write JSON (append new task)
        Storage-->>React: Persisted
        React->>Browser: Update state & re-render list
    else Invalid date (optional)
        React->>React: Exclude dueDate field
        React->>Storage: Write task without dueDate
        Storage-->>React: Persisted
        React->>Browser: Re-render
    end
    opt Future enhancement
        React->>API: POST /tasks (JSON payload)
        API->>API: (Validate / store in memory)
        API-->>React: 201 Created + task id
    end
    Browser-->>User: Task appears in list
```
