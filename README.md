# oddball-code-challenge-repo-1754927647743

# Coding Challenge

## Problem Description
You are tasked with creating a simple CI/CD pipeline for a sample application using GitHub Actions and Terraform. The application consists of a Dockerized web service that serves a static HTML page. The goal is to automate the deployment of this application to an AWS ECS (Elastic Container Service) environment.

Your pipeline should include the following:
1. Build the Docker image for the web service.
2. Push the built image to AWS ECR (Elastic Container Registry).
3. Deploy the Docker container to an AWS ECS cluster using Terraform.
4. Ensure that the necessary IAM roles and policies are created to allow the ECS tasks to run.

## Requirements
- Use GitHub Actions for CI/CD automation.
- Use Terraform to provision the AWS resources.
- The Dockerfile for the web service must be present.
- Ensure that the pipeline runs successfully and deploys the application to AWS.
- Include a README file that explains how to set up and run the pipeline locally.

## Technical Specifications
You will be provided with the following starter files:

### 1. Dockerfile
```dockerfile
# Use the official nginx image
FROM nginx:alpine

# Copy static HTML page to the nginx HTML directory
COPY index.html /usr/share/nginx/html

# Expose the port nginx is running on
EXPOSE 80
```

### 2. index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Sample App</title>
</head>
<body>
    <h1>Welcome to My Sample App</h1>
    <p>This is a static page served by Nginx.</p>
</body>
</html>
```

### 3. terraform/main.tf
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecr_repository" "my_app" {
  name = "my-sample-app"
}

resource "aws_ecs_cluster" "my_app_cluster" {
  name = "my-sample-app-cluster"
}

resource "aws_ecs_task_definition" "my_app_task" {
  family                   = "my-sample-app-task"
  container_definitions    = jsonencode([{
    name      = "my-sample-app"
    image     = "${aws_ecr_repository.my_app.repository_url}:latest"
    memory    = 512
    cpu       = 256
    essential = true
    portMappings = [{
      containerPort = 80
      hostPort      = 80
    }]
  }])
}

resource "aws_ecs_service" "my_app_service" {
  name            = "my-sample-app-service"
  cluster         = aws_ecs_cluster.my_app_cluster.id
  task_definition = aws_ecs_task_definition.my_app_task.id
  desired_count   = 1
}
```

### 4. .github/workflows/ci-cd.yml
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Log in to ECR
        run: |
          aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-west-2.amazonaws.com

      - name: Build Docker image
        run: |
          docker build -t my-sample-app .

      - name: Push to ECR
        run: |
          docker tag my-sample-app:latest ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-west-2.amazonaws.com/my-sample-app:latest
          docker push ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-west-2.amazonaws.com/my-sample-app:latest

      - name: Deploy to ECS
        run: |
          terraform init
          terraform apply -auto-approve
```

## Evaluation Criteria
- Successful execution of the CI/CD pipeline.
- Proper use of GitHub Actions and Terraform.
- Code quality and organization.
- Completeness and clarity of the README file.
- Proper handling of secrets and AWS credentials.

## Submission Instructions
1. Fork the provided repository containing the starter files.
2. Implement the necessary changes to ensure the CI/CD pipeline works as specified.
3. Commit and push your changes to your forked repository.
4. Submit a pull request to the original repository with a description of your modifications and improvements.
5. Ensure your README is clear and provides instructions on how to set up and run the pipeline. 

Good luck!