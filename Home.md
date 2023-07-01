# Introduction

This Wiki provides an overview of the Forum application built with Java Spring, SvelteKit, MySQL, Grafana and Prometheus. The Forum application is designed to provide users with a platform to discuss various topics and share their opinions.
This page provides a concise overview of the Forum for further information visit the other pages of the documentation.

# [[Product Requirements|Product Requirements Document: Forum]]

The Forum application comes with the following features:

- User registration and login
- Posts and comments 
- Searching for Posts
- Viewing user profiles
- Attatch files to posts
- Upload profile picture

The Forum application may get expanded by following features:

- User authentication with LDAP
- Rate posts
- Sort posts by various criteria
- Profile customization (Banner, badges, ...)

# [[Technical product specifications|Technical Product Specifications: Forum]]



# Architecture
The Forum application is built using a Monolithic architecture with the following components:

- [[Frontend: SvelteKit|SvelteKit]]
- [[Backend: Java Spring Boot|Java Spring Boot]]
- [[Database: MariaDB|SQL Database]]
- [[Metrics: Prometheus|Prometheus]]
- [[Monitoring: Grafana|Grafana]]
## Docker Compose:

![docker](https://github.com/FinnPL/Forum/assets/108749108/faed0611-9608-4554-980e-86a764e29212)

## Layer:

![image](https://user-images.githubusercontent.com/77006988/230127615-9b30081f-4c7d-412b-9501-27c70ba9b5da.png)

```mermaid

sequenceDiagram
    Frontend->>PostController: Add new post API request
    PostController->>PostService: Add new post
    PostService->>PostRepository: Save post
    PostRepository-->>PostService: 
    PostService-->>PostController: 
    PostController-->>Frontend: Return Postresponse as Responseentity
```


