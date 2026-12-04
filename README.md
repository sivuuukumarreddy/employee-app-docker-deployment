# Employee Application - Docker Deployment

## Project Overview
This project demonstrates containerization and deployment
of an Employee Management Web Application using Docker.

## Technologies
- Linux
- Docker
- Nginx
- HTML
- Git and GitHub

## Project Structure
- app/index.html - Application source code
- Dockerfile - Docker image configuration
- .dockerignore - Files excluded from build context

## Docker Image Versions
- employee-app:v1
- employee-app:v2

## Application Deployment
Version 1:
docker run -d --name employee-container -p 8088:80 employee-app:v1

Version 2:
docker run -d --name employee-v2 -p 8081:80 employee-app:v2

## Docker Networking
- Network: employee-network
- Containers: employee-container, employee-test
- Tested container communication using Docker DNS.

## Docker Storage
- Named volume: employee-data
- Bind mount: Application files mounted into Nginx.

## Verification Commands
docker images
docker ps -a
docker network ls
docker volume ls
docker stats
curl http://localhost:8088

## Lifecycle Management
Demonstrated start, stop, restart, logs and inspect commands.

## Conclusion
Successfully containerized and deployed the Employee
Management Application using Docker.
