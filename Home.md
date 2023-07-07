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



## Architecture
Schoolforum is a web-based forum platform that utilizes the Client-Server model and leverages Docker and Docker Compose for containerization and orchestration. Docker is a popular platform that allows developers to package applications and their dependencies into containers, providing consistency and portability across different environments. Docker Compose is a tool that simplifies the management of multi-container Docker applications.


![docker](https://github.com/FinnPL/Forum/assets/108749108/faed0611-9608-4554-980e-86a764e29212)

### [[Frontend: Svelte|Svelte]]

The Svelte container hosts the frontend portion of the Schoolforum application. Svelte is a JavaScript framework that compiles code at build time, resulting in highly efficient and performant web applications. It handles the user interface, interactions, and presentation of data.
 
### [[Backend: Java Spring Boot|Java Spring Boot]]

The Java Spring Boot container houses the backend logic of the Schoolforum application. Spring Boot is a popular Java framework for building robust and scalable web applications. It provides features such as RESTful APIs, data persistence, security, and business logic implementation.

### [[Database: MariaDB|SQL Database]]

The MariaDB container holds the database system used by the Schoolforum application. MariaDB is a widely used open-source relational database 
management system that is compatible with MySQL. It stores and manages the application's data, ensuring reliable data persistence and retrieval.

### [[Metrics: Prometheus|Prometheus]]

The Prometheus container is responsible for collecting and storing metrics related to the Schoolforum application. Prometheus is a monitoring and alerting toolkit that specializes in gathering time-series data. It enables monitoring and analysis of various system and application metrics, such as response times, error rates, and resource usage.

### [[Monitoring: Grafana|Grafana]]

The Grafana container provides a visualization and monitoring interface for the Schoolforum application. Grafana is an open-source analytics and monitoring platform that allows users to create interactive dashboards and visualizations based on data from various sources, including Prometheus. It enables real-time monitoring, data exploration, and alerting for the system.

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


