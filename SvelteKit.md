### Example Post flow, used by all Post request but login/register
```mermaid
 flowchart TD
    A[User presses Post Button] -->|Bearer token gets automatically added| B(Fetch POST request)
    B --> C{Backend Response}
    C --> D[Post Succesful]
    C --> F[403->userid expired]
    C --> G[Invalid Input]
```