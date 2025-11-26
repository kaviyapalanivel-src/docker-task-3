Docker Nginx Setup on AWS EC2

This project demonstrates how to deploy a simple Nginx web server using Docker on an AWS EC2 instance.

Prerequisites

AWS EC2 instance (Amazon Linux 2023 recommended)

SSH access to EC2 instance

Docker installed on the EC2 instance

PEM key file for SSH

Step 1: Connect to EC2 Instance

Open your terminal and run:

ssh -i "docker-task-3.pem" ec2-user@<EC2-PUBLIC-IP>


Make sure your PEM file is accessible and has correct permissions (chmod 400 docker-task-3.pem).

Step 2: Update & Install Docker
sudo dnf update -y
sudo dnf install docker -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ec2-user


You may need to log out and back in for Docker group permissions to take effect.

Verify installation:

docker --version

Step 3: Prepare Web Page & Dockerfile

Create a simple index.html:

<!DOCTYPE html>
<html>
<head>
    <title>My Nginx Page</title>
</head>
<body>
    <h1>Welcome to My Nginx Server!</h1>
</body>
</html>


Create a Dockerfile:

# Use official Nginx image
FROM nginx:latest

# Copy local HTML file to container
COPY index.html /usr/share/nginx/html/index.html

# Expose port 80
EXPOSE 80

Step 4: Build Docker Image

Run the following command inside the folder containing Dockerfile and index.html:

docker build -t mynginx .


mynginx is the name of your Docker image.

Step 5: Run Docker Container
docker run -d -p 8080:80 --name mynginx-container mynginx


-d → Run container in detached mode

-p 8080:80 → Map EC2 port 8080 to container port 80

--name mynginx-container → Give container a custom name

Verify container is running:

docker ps

Step 6: Access Your Web Page

Open your browser and navigate to:

http://<EC2-PUBLIC-IP>:8080


You should see your index.html content.

To check my browser in browser --> curl localhost

<img width="1343" height="683" alt="image" src="https://github.com/user-attachments/assets/e3a788ba-d0c0-4cd1-808e-9ad95b7bbbbf" />
