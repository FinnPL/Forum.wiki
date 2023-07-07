We have chosen Svelte as our framework of choice because it offers several advantages. With Svelte, we can develop high-quality web applications that provide an impressive user experience.

The unique feature of Svelte is that the code is optimized during the build process to create faster and leaner applications. This allows us to ensure that our application runs smoothly and responds quickly to user interactions. Svelte is a compiler, which enables a particularly good developer experience, setting it apart from most conventional frameworks.

The syntax of Svelte requires little initial familiarization, as it is intuitive and quick to learn. Through the clear separation of HTML, CSS, and JavaScript or TypeScript, we can structure our code well and maintain and expand it more easily.

Sequence Diagram about GHSE Authentication.
```mermaid
sequenceDiagram
    actor Joe
    participant Forum_Frontend
    participant GHSE_Auth 
    participant Forum_Backend 
    Joe->> Forum_Frontend: Presses Auth
    Forum_Frontend->> GHSE_Auth: Redirection
    GHSE_Auth-->>Forum_Frontend:Sends user data
    Joe->>Forum_Frontend:Sets password
    Forum_Frontend->>Forum_Backend: Sends data with signature
    Forum_Backend-->>Forum_Frontend: Sends token
    Note right of Forum_Backend: Data gets verified with signature
    Forum_Frontend-->>Joe:Registration succesful
    Note right of Joe: Joe is logged in
```

Sequence Diagram about Login.
```mermaid
sequenceDiagram
    actor Joe
    participant Forum_Frontend
    participant Forum_Backend  
    Joe->> Forum_Frontend: Types Login data
    Forum_Frontend->> Forum_Backend: verifies data
    Forum_Backend-->>Forum_Frontend: sends token
    Forum_Frontend-->>Joe: Login succesful
```

Sequence Diagram about creating a  post.

```mermaid
sequenceDiagram
    actor Joe
    participant Forum_Frontend
    participant Forum_Backend  
    Joe->> Forum_Frontend: types content/uploads image
    Forum_Frontend->> Forum_Backend: sends data + valid token
    Forum_Backend-->>Forum_Frontend: response with post id
    Forum_Frontend-->>Joe: redirection to post
```

Sequence Diagram about searching for "school".
```mermaid
sequenceDiagram
    actor Joe
    participant Forum_Frontend
    participant Forum_Backend  
    Joe->> Forum_Frontend: searches posts about "school"
    Forum_Frontend->> Forum_Backend: request list of posts with search parameter "school"
    Forum_Backend-->>Forum_Frontend: response with list of posts containing "school"
    Forum_Frontend-->>Joe: Shows posts about "school"
```


