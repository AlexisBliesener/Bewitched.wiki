```mermaid
graph TD
    A[Patrolling] --> B{Player Spotted}
    B -- Yes --> C[Keep it]
    B -- No --> A[Patrolling]
    D --> B