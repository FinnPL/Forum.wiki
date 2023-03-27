## Introduction

This Wiki provides an overview of the Forum application built with Java Spring, SvelteKit, MySQL, Grafana and Prometheus. The Forum application is designed to provide users with a platform to discuss various topics and share their opinions.
This page provides a concise overview of the Forum for further information visit the other pages of the documentation.

## Features

The Forum application comes with the following features:

- User registration and login
- Posts and comments 
- Searching for Posts
- Viewing user profiles
- Attatch files to posts
- Upload profile picture

## Planned Features

The Forum application may get expanded by following features:

- User authentication with LDAP
- Rate posts
- Sort posts by various criteria
- Profile customization (Banner, badges, ...)

## Architecture
The Forum application is built using a Monolithic architecture with the following components:

- [[Frontend: SvelteKit|SvelteKit]]
- [[Backend: Java Spring Boot|Java Spring Boot]]
- [[Database: MySQL|SQL Database]]
- [[Metrics: Prometheus|Prometheus]]
- [[Monitoring: Grafana|Grafana]]

### Layer

![grafik](https://user-images.githubusercontent.com/108749108/227986329-709eb2e1-ad19-4187-a3f8-72b5fa25ea69.png)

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

