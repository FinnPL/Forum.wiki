Sequence Diagram Authentication with GHSE Authentication.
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