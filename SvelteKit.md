### Login/Register flowchart
```mermaid
 flowchart TD
    A[User Sends Login/Register Data] --> B(Fetch POST Request)
    B --> C{Backend Response}
    C --> D[Username Already Exists]
    C --> F[Login Succesful/Register Succesful]
    C --> G[Invalid Input]
    F --> X[Frontend Receives UserID, Username, token]
    X --> Z[Saves Them in Cookies]

```


### Example Post flowchart, used by all Post/Put request but login/register
```mermaid
 flowchart TD
    A[User Presses Post Button] -->|Bearer Token Gets Automatically Added| B(Fetch POST Request)
    B --> C{Backend Response}
    C --> D[Post Succesful]
    C --> F[403->Userid Expired]
    C --> G[Invalid Input]
```
### Example Get Flow for all Get Request
```mermaid
 flowchart TD
    A[Frontend Automatically Sends Dynamically GET Request] -->|Bearer Token Gets Automatically Added| B(Fetch GET Request)
    B --> C{Backend Response}
    C --> D[Json Response]
    C --> F[403->Userid Expired]
    C --> G[Invalid Request]
    D --> H[Frontend Displays Json Data/Image]
```