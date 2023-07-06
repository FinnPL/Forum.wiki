Sequence Diagram about GHSE Authentication.
```mermaid
sequenceDiagram
    actor Joe
    participant Forum_Login
    participant GHSE_Auth  
    Joe->> Forum_Login: Presses Auth
    Forum_Login->> GHSE_Auth: Redirection
    GHSE_Auth-->>Forum_Login:Sends user data
    Joe->>Forum_Login:Sets password
    Forum_Login-->>Joe:Registration succesful
    Note right of Joe: Login gets executed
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