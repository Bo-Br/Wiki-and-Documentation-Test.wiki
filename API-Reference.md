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
    class categorie {
        +int id
        +string title
        +complete()
    }
    User "1" --> "*" Task : owns
    categorie --> "*" Task : owns

```