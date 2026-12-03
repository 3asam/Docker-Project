# Project 02 — Static Website Deployment Using a Custom Docker Image

## Project Overview

In this project, I cloned an existing website from the Course-Docker GitHub repository to my AWS EC2 instance. My goal was to practice containerization, deployment, and Docker image management.

## How I Built the Project

- I inspected the website source files to understand the application before containerizing it.

- I created a Dockerfile and used Nginx as the base image because it can serve static website files such as HTML, CSS, and JavaScript.

- I used the `COPY` instruction to include the website files in the Docker image under `/usr/share/nginx/html`, the default document root of the Nginx image.

- I deployed the website by running a container and mapping a host port to port `80` inside the container, allowing me to access the website through my browser.

- I created another Docker image from the container and pushed the image to Docker Hub.

- I then ran a new container from that image using a different host port to test the deployment and avoid a port conflict with the first container.

## What I Learned

This project helped me understand how to containerize an existing application, build custom Docker images, publish container ports, and distribute images through a container registry.

Unlike my first project, which used a bind mount, this project packages the website files inside the Docker image, so the deployed container does not depend on a separate website directory on the host.

## Source Code

The original website comes from [MenaMagdyHalem/Course-Docker](https://github.com/MenaMagdyHalem/Course-Docker). My contribution focuses on containerization, Docker image management, and deployment, not the original website development.
