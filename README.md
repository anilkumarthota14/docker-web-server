# Docker Web Server

## Project Overview
This project demonstrates how to deploy a simple HTML website inside an Nginx Docker container.

## Technologies Used
- Docker
- Nginx
- HTML

## Features
- Dockerized web server
- Nginx container
- Custom HTML page
- Accessible through localhost:8080

## Docker Commands

Build the image:

```bash
docker build -t my-web-server .
```

Run the container:

```bash
docker run -d -p 8080:80 --name my-web-container my-web-server
```

## Output

Open:

http://localhost:8080

Author:
Anil Kumar Thota
