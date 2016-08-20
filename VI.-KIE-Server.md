# 22. KIE Execution Server
## 22.1. Overview
### 22.1.1. Glossary
## 22.2. Installing the KIE Server
### 22.2.1. Bootstrap switches
### 22.2.2. Installation details for different containers
## 22.3. Kie Server setup
### 22.3.1. Managed Kie Server
### 22.3.2. Unmanaged KIE Execution Server
## 22.4. Creating a Kie Container
## 22.5. Managing Containers
### 22.5.1. Starting a Container
### 22.5.2. Stopping and Deleting a Container
### 22.5.3. Updating a Container
## 22.6. Kie Server REST API
### 22.6.1. [GET] /
### 22.6.2. [POST] /
### 22.6.3. [GET] /containers
### 22.6.4. ?[GET] /containers/{id}
### 22.6.5. [PUT] /containers/{id}
### 22.6.6. [DELETE] /containers/{id}
### 22.6.7. [POST] /containers/instances/{id}
### 22.6.8. [GET] /containers/{id}/release-id
### 22.6.9. [POST] /containers/{id}/release-id
### 22.6.10. [GET] /containers/{id}/scanner
### 22.6.11. [POST] /containers/{id}/scanner
### 22.6.12. Native REST client for Execution Server
## 22.7. OptaPlanner REST API
### 22.7.1. [GET] /containers/{containerId}/solvers
### 22.7.2. [PUT] /containers/{containerId}/solvers/{solverId}
### 22.7.3. [GET] /containers/{containerId}/solvers/{solverId}
### 22.7.4. [POST] /containers/{containerId}/solvers/{solverId}
### 22.7.5. [GET] /containers/{containerId}/solvers/{solverId}/bestsolution
### 22.7.6. [DELETE] /containers/{containerId}/solvers/{solverId}
## 22.8. Controller REST API
### 22.8.1. [GET] /management/servers
### 22.8.2. [GET] /management/server/{id}
### 22.8.3. [PUT] /management/server/{id}
### 22.8.4. [DELETE] /management/server/{id}
### 22.8.5. [GET] /management/server/{id}/containers
### 22.8.6. [GET] /management/server/{id}/containers/{containerId}
### 22.8.7. [PUT] /management/server/{id}/containers/{containerId}
### 22.8.8. [DELETE] /management/server/{id}/containers/{containerId}
### 22.8.9. [POST] /management/server/{id}/containers/{containerId}/status/started
### 22.8.10. [POST] /management/server/{id}/containers/{containerId}/status/stopped
## 22.9. Kie Server Java Client API
### 22.9.1. Maven Configuration
### 22.9.2. Client Configuration
### 22.9.3. Server Response
### 22.9.4. Server Capabilities
### 22.9.5. Kie Containers
### 22.9.6. Managing Containers
### 22.9.7. Available Clients for the Decision Server
### 22.9.8. Sending commands to the server
### 22.9.9. Listing available business processes