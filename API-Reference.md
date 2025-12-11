## Diagramme de séquence
Un diagramme de séquence montre comment les objects ou composant d'un systheme interagissent dans le temps. Il représente les messages échangés entrer les patricipants (acteurs ou systèmes) sous forme de flèche verticales et horizontales.

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Database

    Client->>API: POST /users
    API->>Database: INSERT user
    Database-->>API: User created
    API-->>Client: 201 Created
```