# Jenkins Master-Slave Assignment Guide

## Step 1 — Prepare the Code
Add a slave container to the project:
- Create `jenkins-slave/Dockerfile` — slave image with Java + SSH server
- Update `compose.yml` — add slave service

## Step 2 — Run Docker
```bash
docker compose up -d
```
Master and Slave containers will start together.

## Step 3 — Configure Jenkins Master (Web UI)
1. Open browser at `http://localhost:8080`
2. Complete initial setup (enter admin password)
3. Install recommended plugins

## Step 4 — Add Slave Node (Web UI)
1. Go to Manage Jenkins → Nodes
2. Add new node named `slave-01`
3. Set slave container IP + SSH credentials

## Step 5 — Create Pipeline Job (Web UI)
1. Create a new Pipeline job
2. Point it to the `Jenkinsfile` in the project

## Step 6 — Run the Pipeline
1. Click Build Now
2. Check logs — job must run on `slave-01`
3. See hostname, whoami, uname -a output = success
