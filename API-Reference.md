## Diagramme de séquence
Un diagramme de séquence montre comment les objets ou composants d'un système interagissent dans le temps. Il représente les messages échangés entre les participants (acteurs ou systèmes) sous forme de flèches verticales et horizontales.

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



## Un diagramme de classe 

Un diagramme de classe représente les objets d'un système, leurs attributs, leurs méthodes et les relations entre eux.

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +login()
        +logout()
    }
    class Task {
        +int id
        +string title
        +boolean completed
        +complete()
    }
    class Categories {
       +int id
       +string title
       +complete()
    }
    User "1" --> "*" Task : owns
    Catégories "1" --> "*" Task : owns
```