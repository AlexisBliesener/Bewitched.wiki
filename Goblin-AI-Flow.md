```mermaid
graph TD
    A[Patrolling] -- Player Spotted --> B[Chase]
    A -- Yes --> B[Chase]
    B -- Can't See Player --> D[Searching]
    D --> E{Reached Last Known Location}
    B -- Player in Surrounding Range --> C[Surround]
    C -- Player Left Surrounding Range --> B[Chase]