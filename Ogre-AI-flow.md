```mermaid
graph TD
    A[Patrolling] -- Player Spotted --> B[Chase]
    E -- Can't See Player --> A[Patrolling]
    E -- Can See Player --> B[Chase]
    F -- Boulder Picked --> G[Throw Boulder]
    G -- Attack Over --> B[Chase]
    B -- Player in Close Range --> H[Primary Club Attack]
    H -- Attack Over --> B[Chase]
    B -- Player Lost --> E{Reached Last Known Location}
    H -- Attack Cooldown Over --> B[Chase]
    F -- Player Too Close --> H[Primary Club Attack]
    B -- Approaching Player --> I[Surround]
    I -- Player Too Close --> H[Primary Club Attack]
    I -- Player Left Surrounding Range --> F[Pick Up Boulder]
```