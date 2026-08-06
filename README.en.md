# GitLab CI/CD + Ansible Automated Deployment

## Overview

A CI/CD pipeline that automates building a Docker image, pushing it to a private registry, and deploying it to production nodes via Ansible. This project targets **traditional VM / bare-metal Linux environments** (as opposed to Kubernetes) — a common setup for teams that haven't (yet) moved to container orchestration.

## Architecture

![Architecture diagram](docs/architecture.png)

1. **GitLab CI/CD** (self-hosted runner) triggers on push
2. **Build stage** — builds a Docker image and pushes it to a private Docker registry
3. **Deploy stage** — an Ansible playbook copies the `docker-compose` definition to the target nodes and brings the service up using the `docker-compose` Ansible module
4. **Node bootstrap** (separate playbook, run once per new node) — prepares a fresh Ubuntu host for the pipeline:
   - Creates an LVM logical volume and formats it as XFS
   - Mounts the volume under `/data`
   - Configures Docker's APT repository/keyring
   - Installs Docker and Docker Compose

## Tech Stack

- GitLab CI/CD (self-hosted runner)
- Ansible (inventory-based multi-node automation)
- Docker / Docker Compose
- Linux (Ubuntu), LVM, XFS

## What This Demonstrates

- Designing a full build → registry → deploy pipeline from scratch
- Automating environment provisioning for new nodes (disk, filesystem, container runtime) so servers can join the fleet with zero manual setup
- Managing multi-node deployment via Ansible inventory — a pattern useful for any team running services directly on VMs, independent of Kubernetes

## Note

Hostnames, usernames, and IP addresses in this repository are illustrative placeholders and have been anonymized for public sharing.
