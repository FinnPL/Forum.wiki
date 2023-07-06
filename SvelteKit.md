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
    Note right of Forum_Backend: Data get verified with signature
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

Status whether you are logged in.
```mermaid
stateDiagram-v2
    [*] --> Login
    Login --> [*]
    Login --> Using
    Using --> Login
    Using --> LogOut
    LogOut --> [*]
```


