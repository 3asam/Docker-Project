# Static HTML Website Deployment Using Docker Compose

## Project Overview

In this project, I used Docker Compose to deploy a simple HTML page about my DevOps and Cloud Engineering learning journey on an AWS EC2 instance running Ubuntu.

## How I Built the Project

- Inside `compose.yml`, I defined a service called `deployPageHtml`.
- I used the Nginx image to create a container named `html` to serve my static website.
- I published port `8080` on the host and mapped it to port `80` inside the container, allowing me to access the website from my browser.
- I created a directory called `website` on the host and placed my `index.html` file inside it.
- I used a bind mount to connect the host directory to `/usr/share/nginx/html` inside the Nginx container.
- I configured the bind mount as read-only (`:ro`) because Nginx only needs to read the website files, not modify them.
- I separated the website directory from the Git repository metadata and Docker Compose file so that Nginx serves only the website files.
- I used Git and GitHub to manage the project source code and a Personal Access Token (PAT) to authenticate my push over HTTPS.

## Project Structure

```text
Docker-Project/
├── compose.yml
├── README.md
└── website/
    └── index.html
```

## How to Run the Project

Prerequisites: Docker Engine and Docker Compose.

```bash
git clone https://github.com/3asam/Docker-Project.git
cd Docker-Project
docker compose config
docker compose up -d
```

The Compose file should use a relative path so that the project can run on different machines:

```yaml
volumes:
  - ./website:/usr/share/nginx/html:ro
```

Test the website:

```bash
curl -I http://localhost:8080
```

Open `http://localhost:8080` on the Docker host, or `http://<EC2-PUBLIC-IP>:8080` from a remote browser if the EC2 security group permits TCP traffic on port 8080 from your IP address.

To stop the project:

```bash
docker compose down
```

## What I Learned

This project helped me understand how Docker Compose, port mapping, bind mounts, and Nginx work together to deploy a static website. I also practiced troubleshooting an Nginx 403 error, GitHub token permissions, and a rejected Git push by fetching and merging remote changes.
