## Structure 
![image](https://user-images.githubusercontent.com/77006988/227998618-90be8f19-2183-4038-8c9c-e8a6bbabbf68.png)
## Example Sequence Diagram for Adding new Post
```mermaid
sequenceDiagram
    Frontend->>+JwtAuthenticationFilter: Add new post request
    JwtAuthenticationFilter->>+jwtService: Check Token 
    jwtService-->>-JwtAuthenticationFilter: Token is Valid 
    JwtAuthenticationFilter->>+PostController: forward new post Request
    PostController->>+UserService: get User
    UserService->>+UserRepository: findbyUsername
    UserRepository-->>-UserService: User DAO
    UserService-->>-PostController: User DAO
    PostController->>+PostService: Add new Post
    PostService->>+PostRepository: Save post
    PostRepository-->>-PostService: ‎
    PostService-->>-PostController: 
    PostController-->>-Frontend: Post DAO as ResponseEntity
```
## API
> [[Posts|Posts]]

> [[User|User]]

> [[Comment|Comment]]

> [[FileData|FileData]]

> [[Admin|Admin]]

> [[Authentication|Authentication]]

