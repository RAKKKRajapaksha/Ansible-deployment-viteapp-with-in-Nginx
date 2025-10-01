Frontend Static Site Deployment using Ansible

This project provides an Ansible playbook to automate the deployment of a React Vite frontend application on an Ubuntu EC2 instance. The playbook installs and configures Nginx to serve the static site, installs Node.js for building the frontend, clones the frontend repository, builds the application, and safely applies a custom Nginx configuration. This setup ensures a repeatable, reliable deployment process that can be executed from your local machine.

-Features

Installs and configures Nginx for serving static content

Installs Node.js and npm for frontend build

Clones the React Vite frontend repository automatically

Builds the frontend application (npm install + npm run build)

Removes default Nginx configuration and applies a custom site config

Restarts Nginx safely and enables the service

Supports single-command deployment via Ansible

Prerequisites

Local machine:

Ansible installed (ansible --version)

Python 3

EC2 private key (.pem)

EC2 instance:

Ubuntu 24.04 LTS

Public IP accessible

Security group allows inbound SSH (port 22) and HTTP (port 80)