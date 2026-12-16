# Containerizing an NGINX Web Server with Docker (EK-WEB01)

## Project Overview
This project documents the migration of a website running on a bare-metal NGINX installation to a containerized NGINX setup using Docker on a Linux server (`EK-WEB01`). After verifying the containerized deployment, the legacy host-level NGINX service was cleanly decommissioned to eliminate port conflicts and reduce host OS clutter.

## Architecture Shift
* **Before:** Visitor → Host OS (`EK-WEB01`, Port 80/443) → Host NGINX → Website Files
* **After:** Visitor → Host OS (`EK-WEB01`, Port 80/443) → Docker Engine (Port Mapping) → NGINX Container → Website Files

## Key Steps Performed
1. Installed and configured Docker Engine on `EK-WEB01`.
2. Deployed an NGINX Docker container and mounted/transferred the website files.
3. Configured port mapping to route incoming HTTP/HTTPS traffic from the host to the container.
4. Verified website availability and traffic routing.
5. Stopped and removed the legacy bare-metal NGINX installation to prevent port conflicts.

## What I Learned
* How the Linux kernel manages hardware resources and shares them directly with Docker containers without VM overhead.
* The difference between container isolation (dedicated internal IP, filesystem, and processes) and the web server software (NGINX) running inside it.
* How Docker port mapping bridges host OS ports to container ports.

## Tech Stack
* **OS:** Linux (`EK-WEB01`)
* **Containerization:** Docker
* **Web Server:** NGINX
