```mermaid
graph TD
    A[Start] --> B{Is it working?}
    B -- Yes --> C[Keep it]
    B -- No --> D[Fix it]
    D --> B