# Guestbook Application (Kubernetes Final Project)

Simple guestbook web front end with a text input and submit button, containerised with Docker and deployed to Kubernetes with Horizontal Pod Autoscaling, rolling updates and rollbacks.

- `index.html` — Guestbook – v2 front end
- `Dockerfile` — nginx image, COPY index.html, EXPOSE 80
- `deployment.yml` — Kubernetes Deployment (v2 image, CPU request 200m / limit 500m) and Service
