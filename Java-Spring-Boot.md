## Structure 
![image](https://user-images.githubusercontent.com/77006988/230793415-495f6b8d-db96-419d-9c60-357f2b0518b5.png)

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

