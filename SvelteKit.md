### Example Post flowchart, used by all Post request but login/register
```mermaid
 flowchart TD
    A[User presses Post Button] -->|Bearer token gets automatically added| B(Fetch POST request)
    B --> C{Backend Response}
    C --> D[Post Succesful]
    C --> F[403->userid expired]
    C --> G[Invalid Input]
```
### Example Get Flow
```mermaid
 flowchart TD
    A[Frontend Automatically Sends Dynamically GET Request] -->|Bearer Token Gets Automatically Added| B(Fetch GET Request)
    B --> C{Backend Response}
    C --> D[Json Response]
    C --> F[403->Userid Expired]
    C --> G[Invalid Request]
    D --> H[Frontend Displays Json Data/Image]
```