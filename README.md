# CI/CD Dockerized Node.js App on AWS EC2

## Project Overview

This project demonstrates a complete DevOps CI/CD pipeline using GitHub Actions, Docker, and AWS EC2.
The application is automatically deployed to an EC2 instance whenever changes are pushed to the main branch.

## Architecture
GitHub → GitHub Actions → AWS EC2 → Docker Container → Live API

## Technologies Used
Node.js

Express.js

Docker

AWS EC2 (Ubuntu)

GitHub Actions (CI/CD)

Linux Server Management

## Features
Dockerized backend application

Cloud deployment on AWS EC2

Automated CI/CD pipeline using GitHub Actions

Continuous deployment on every push

Publicly accessible REST API

## Docker Setup
Build Image : docker build -t backend-app .

Run Container : docker run -d -p 80:5000 --name backend backend-app

## CI/CD Workflow
Developer pushes code to GitHub

GitHub Actions triggers workflow

SSH into EC2 instance

Pull latest code

Rebuild Docker image

Restart container automatically

## Live API

Response:

{
  "message": "Hello from DevOps Docker App"
}

## Project Highlights
Fully automated deployment pipeline

Zero manual server updates required

Real-world DevOps workflow
