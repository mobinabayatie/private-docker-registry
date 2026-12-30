# Private Docker Registry with Sonatype Nexus

A self-hosted Docker Registry infrastructure built with **Sonatype Nexus Repository, Docker Compose, and Nginx** on Rocky Linux.
## Project Overview

I designed and deployed a private Docker Registry infrastructure using three Nexus repository types:

- **Docker Hosted:** Stores and manages internally built Docker images.
- **Docker Proxy:** Caches images retrieved from Docker Hub.
- **Docker Group:** Combines Hosted and Proxy repositories into a single endpoint for Docker clients.

This setup provides a centralized way to manage both private and public container images while reducing repeated downloads from external registries.

## Architecture

The infrastructure consists of two main services managed through Docker Compose:

- **Sonatype Nexus Repository:** Handles image storage, proxying, repository management, and access control.
- **Nginx:** Acts as a reverse proxy, handles HTTPS connections, and routes requests to the appropriate Nexus repository.

Both services communicate through a shared Docker bridge network.

### Repository Endpoints

| Domain | Purpose |
|---|---|
| `nexus.example.com` | Nexus management interface |
| `registry.example.com` | Docker Hosted repository |
| `docker.example.com` | Docker Group repository |

The Docker Group endpoint provides a unified access point for pulling images from internal storage and the configured Docker Hub proxy.

## Technologies Used

- Rocky Linux
- Docker Engine
- Docker Compose
- Sonatype Nexus Repository 3
- Nginx
- OpenSSL
- TLS / HTTPS
- Docker Registry API
- Linux networking and access management

## Implementation

### 1. Nexus Deployment

Deployed Sonatype Nexus Repository as a Docker container using Docker Compose.

Persistent storage was configured to keep repository data available across container recreation.

Resource limits were also defined for the Nexus container:

- Memory limit: 3 GB
- CPU limit: 2 CPUs

The service was configured to restart automatically unless explicitly stopped.

### 2. Repository Configuration

Created and configured the three Docker repository types:

- Docker Hosted for private image storage.
- Docker Proxy for caching Docker Hub images.
- Docker Group to provide a unified endpoint.

The Hosted and Proxy repositories were added as members of the Group repository.

### 3. HTTPS and Reverse Proxy

Configured Nginx as a reverse proxy in front of Nexus.

Created a private Certificate Authority (CA) and used it to sign the server certificate.

The certificate includes the following Subject Alternative Names (SANs):

- `nexus.example.com`
- `registry.example.com`
- `docker.example.com`

Nginx was configured to:

- Redirect HTTP traffic to HTTPS.
- Terminate TLS connections.
- Route requests to the corresponding Nexus connector.
- Forward the original host and client information.
- Support large Docker image uploads.
- Use extended proxy timeouts for image transfers.

The CA certificate was installed on the client side so Docker could verify the server certificate without relying on an insecure registry configuration for the HTTPS endpoints.

### 4. Access Control and Authentication

Configured Nexus authentication and repository-level permissions.

Created separate roles and users for different responsibilities:

| Role | Access |
|---|---|
| Admin | Full repository and system administration |
| Developer | Push images to Hosted and pull images through Group |
| Production | Pull-only access through Group |

Anonymous access was disabled to ensure that repository access requires authentication.

The Docker Bearer Token Realm was enabled to support Docker client authentication.

### 5. Image Management and Testing

Tested the main repository workflows:

- Pushing private images to the Hosted repository.
- Pulling private images through the Group repository.
- Pulling public images through the Group repository.
- Verifying that public images are cached in the Proxy repository.
- Checking that authenticated users can access repositories according to their assigned permissions.
- Confirming that users without valid credentials cannot access protected repositories
## Security Measures

The following security mechanisms were implemented:

- HTTPS using a private CA and server certificate.
- TLS termination through Nginx.
- Authentication for Docker repository access.
- Disabled anonymous access.
- Role-based repository permissions.
- Read-only mounts for Nginx configuration and certificate files.
- Persistent Nexus storage.
- Resource limits for the Nexus container.

## Project Structure

```text
pixel-lab/
├── ca/
│   ├── ca.crt
│   └── ca.key
├── nginx/
│   ├── certs/
│   │   ├── server.crt
│   │   ├── server.key
│   │   ├── server.csr
│   │   └── server.ext
│   └── conf.d/
│       └── nexus.conf
├── nexus-data/
├── nexus-compose.yml
├── nginx-compose.yml
└── README.md
```


