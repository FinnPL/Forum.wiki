# Overview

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