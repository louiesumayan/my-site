# My Site - Dockerized nginx Website

My first DevOps project while learning to become a Cloud Engineer.

## What it does
- Serves a custom website with nginx
- Packaged as a Docker image (nginx:alpine)

## How to run
docker build -t louie-site:v1 .
docker run -d -p 8090:80 louie-site:v1

Then open http://localhost:8090

## Skills used
Linux, Docker, Git, nginx
