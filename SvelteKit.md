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
```

Sequence Diagram about GHSE Login.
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