# Overview
## Layer

## Sequence diagram
### New Post
```mermaid

sequenceDiagram
    Frontend->>PostController: Add new post request
    PostController->>Post: Create new Post
    Post-->>PostController: Return new post
    PostController->>PostService: Add generated post
    PostService->>PostRepository: Save post
    PostRepository-->>PostService: 
    PostService-->>PostController: 
    PostController->>PostResponse: Create new Postresponse
    PostResponse-->>PostController: Return new Postresponse
    PostController-->>Frontend: Return Postresponse as Responseentity
```
# SQL Database
## Entity Relationship Diagram
```mermaid
    erDiagram
    User {
        UUID id  PK
        string Username 
        string Bio
        String Password
        Enum Role 
    }
    Post {
        UUID id PK
        UUID User FK
        string Title
        string Content
        DateTime CreatedAt
        Boolean edited

    }
    Comment {
        UUID id PK
        UUID User FK
        UUID Post FK
        string Content
        DateTime CreatedAt
    }
    User ||--o{ Post : "author"
    User ||--o{ Comment : "author"
    Post ||--o{ Comment : "comments"
```

