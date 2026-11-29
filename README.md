# Python Flask CI/CD Pipeline using GitHub Actions and OpenShift Pipelines

## Project Overview

This project demonstrates the implementation of a Continuous Integration and Continuous Delivery (CI/CD) pipeline using GitHub Actions, Tekton, and Red Hat OpenShift.

The pipeline automates code linting, unit testing, and application deployment.

## Technologies Used

- Python
- Flask
- GitHub
- GitHub Actions
- flake8
- nose2
- Tekton
- Red Hat OpenShift
- Kubernetes

## Project Features

1. Automated code checkout using GitHub Actions.
2. Python code quality checks using flake8.
3. Automated unit testing using nose2.
4. Tekton tasks for pipeline automation.
5. OpenShift deployment support.
6. Persistent storage using PersistentVolumeClaim.

## Application

The sample application is a simple Flask web application that returns a welcome message.

## CI/CD Workflow

1. Developer pushes code to GitHub.
2. GitHub Actions starts the workflow.
3. The application is checked using flake8.
4. Unit tests are executed using nose2.
5. Tekton manages pipeline tasks.
6. OpenShift deploys the application.

## Conclusion

This project demonstrates how CI/CD practices improve software quality, reduce integration risks, and automate application deployment.
