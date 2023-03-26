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
