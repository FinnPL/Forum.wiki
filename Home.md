# Introduction

This Wiki provides an overview of the Forum application built with Java Spring, SvelteKit, MySQL, Grafana and Prometheus. The Forum application is designed to provide users with a platform to discuss various topics and share their opinions.
This page provides a concise overview of the Forum for further information visit the other pages of the documentation.

# Features

The Forum application comes with the following features:

- User registration and login
- Posts and comments 
- Searching for Posts
- Viewing user profiles
- Attatch files to posts
- Upload profile picture

# Planned Features

The Forum application may get expanded by following features:

- User authentication with LDAP
- Rate posts
- Sort posts by various criteria
- Profile customization (Banner, badges, ...)

# Architecture
The Forum application is built using a Monolithic architecture with the following components:

- [[Frontend: SvelteKit|SvelteKit]]
- [[Backend: Java Spring Boot|Java Spring Boot]]
- [[Database: MySQL|SQL Database]]
- [[Metrics: Prometheus|Prometheus]]
- [[Monitoring: Grafana|Grafana]]

## Layer:

![image](https://user-images.githubusercontent.com/77006988/227987805-9e95fa8a-ad2c-45e9-875b-6e0352c6b203.png)
### Backend Structure:
 
![image](https://user-images.githubusercontent.com/77006988/227997018-1be7de6a-c1f0-4049-aadc-20730d8fa4a4.png)


### Sequence diagram
#### New Post
```mermaid

sequenceDiagram
    Frontend->>PostController: Add new post request
    PostController->>PostService: Add new post
    PostService->>PostRepository: Save post
    PostRepository-->>PostService: 
    PostService-->>PostController: 
    PostController-->>Frontend: Return Postresponse as Responseentity
```

