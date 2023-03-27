### Login/Register flowchart
```mermaid
 flowchart TD
    A[User Sends Login/Register Data] --> B(Fetch POST Request)
    B --> C{Backend Response}
    C --> D[Username Already Exists]
    C --> F[Login Succesful/Register Succesful]
    C --> G[Invalid Input]
    F --> X[Frontend Receives UserID, Username, token]
    X --> Z[Saves Them In Cookies]

```


https://user-images.githubusercontent.com/107917662/227999476-0764597d-553e-4cb2-8995-9f6144d17181.mp4



### Example Post flowchart, used by all Post/Put request but login/register
```mermaid
 flowchart TD
    A[User Presses Post Button] -->|Bearer Token Gets Automatically Added| B(Fetch POST Request)
    B --> C{Backend Response}
    C --> D[Post Succesful]
    C --> F[403->Userid Expired]
    C --> G[Invalid Input]
```

https://user-images.githubusercontent.com/107917662/227999757-8381b2bb-8c8f-49e4-9aab-5e7547cfbd2e.mp4

https://user-images.githubusercontent.com/107917662/227999905-5a0fb74d-3350-40ca-9cf4-e063c3dc9113.mp4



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