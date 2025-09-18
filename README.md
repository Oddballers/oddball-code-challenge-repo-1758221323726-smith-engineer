# oddball-code-challenge-repo-1758221323726-smith-engineer

# Coding Challenge

## Problem Description
Hello John! We are excited to have you participate in this coding challenge as part of your interview for the DevOps Engineer position at Oddball. In this challenge, you will work on creating a simplified CI/CD pipeline using GitHub Actions that will manage a Dockerized application deployment on AWS. The goal is to demonstrate your understanding of CI/CD practices, AWS environments, and container management.

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Builds a Docker image from a provided Dockerfile.
   - Pushes the image to a Docker registry (e.g., Docker Hub or Amazon ECR).
   - Deploys the container to an AWS service (e.g., ECS or Lambda).
   - Uses Terraform to manage the AWS infrastructure.
   
2. **Infrastructure as Code (IaC)**: You need to create a Terraform configuration that:
   - Defines the necessary AWS resources (e.g., ECS cluster, task definitions, services, IAM roles).
   - Ensures the infrastructure is provisioned before the Docker image is deployed.

3. **Documentation**: Document your workflow and Terraform configurations, explaining:
   - Each step in the GitHub Actions workflow.
   - How the Terraform setup works and how to apply it.

## Technical Specifications
- Use a sample Dockerfile provided below.
- Use the following sample `main.tf` file for your Terraform configuration.
- Assume you have AWS credentials set up on your local environment.
- The pipeline should trigger on pushes to the `main` branch.

### Sample Dockerfile
```dockerfile
# Sample Dockerfile
FROM node:14

WORKDIR /app

COPY package.json .
RUN npm install
COPY . .

CMD ["npm", "start"]
```

### Sample main.tf
```hcl
# Sample Terraform configuration
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecr_repository" "my_app" {
  name = "my-app"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "my_task" {
  family                   = "my-task"
  container_definitions    = jsonencode([{
    name      = "my-app"
    image     = "${aws_ecr_repository.my_app.repository_url}:latest"
    essential = true
    memory    = 512
    cpu       = 256
    portMappings = [{
      containerPort = 80
      hostPort      = 80
    }]
  }])
}

resource "aws_ecs_service" "my_service" {
  name            = "my-service"
  cluster         = aws_ecs_cluster.my_cluster.id
  task_definition = aws_ecs_task_definition.my_task.arn
  desired_count   = 1
}
```

## Evaluation Criteria
- **Functionality**: The pipeline should successfully build, push, and deploy the Docker image.
- **Code Quality**: The code should be clean, well-structured, and follow best practices.
- **Documentation**: Clarity and completeness of the documentation provided.
- **Terraform Configuration**: Correctness and efficiency of the Terraform setup.

## Submission Instructions
1. Create a GitHub repository and push your code into it.
2. Include a README file that outlines how to use your CI/CD pipeline and Terraform setup.
3. Share the link to your repository with the hiring team by the end of the challenge period (90 minutes).

Good luck, John! We look forward to seeing your solution!