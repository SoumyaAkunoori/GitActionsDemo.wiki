**Overview:**
 This Document gives you guidelines and best practices to implement Continuous integration and Continuous Deployment using GitHub Actions for Mars-ODDA-Devops/Reference-implementation-databricks. 

**Azure Databricks:**
Azure Databricks is a unified set of tools for building, deploying, sharing, and maintaining enterprise-grade data solutions at scale. The Azure Databricks Lakehouse Platform integrates with cloud storage and security in your cloud account, and manages and deploys cloud infrastructure on your behalf.

**What is Azure Databricks used for?**
Our customers use Azure Databricks to process, store, clean, share, analyze, model, and monetize their datasets with solutions from BI to machine learning. Use the Azure Databricks platform to build and deploy data engineering workflows, machine learning models, analytics dashboards, and more.

The Azure Databricks workspace provides a unified interface and tools for most data tasks, including:

Data processing workflows scheduling and management
Working in SQL
Generating dashboards and visualizations
Data ingestion
Managing security, governance, and HA/DR
Data discovery, annotation, and exploration
Compute management
Machine learning (ML) modeling and tracking
ML model serving
Source control with Git
In addition to the workspace UI, you can interact with Azure Databricks programmatically with the following tools:

 * REST API
 * CLI
 * Terraform

Azure Databricks Continuous Integration and Continuous Deployment will be done by GitHub Actions here. 

**Why we go with GitHub actions:**
GitHub Actions makes it easy to automate all your software workflows, now with world-class CI/CD. Build, test, and deploy your code right from GitHub. Make code reviews, branch management, and issue triaging work the way you want. GitHub action continuous integration and continuous deployment (CI/CD) Templates are an open source tool that makes it easy for software development teams to use existing CI tooling with Databricks Jobs. Furthermore, it includes pipeline templates with Databricks’ best practices baked in that run on both Azure and AWS so developers can focus on writing code that matters instead of having to set up full testing, integration and deployment systems.

**Goals:**
1.Create a Databricks workspace
2.Set up a GitHub repository
3.Set up GitHub Actions
4.Configure GitHub Secrets
5.Create a deployment package
6.Set up a Databricks cluster
7.Run tests and deploy code



Create a Databricks workspace: Before you start, you need to have a Databricks workspace to work with. If you don't have one, create a new workspace.

Set up a GitHub repository: Create a new GitHub repository for your Databricks project. This repository will be used to store your code and workflow files.

Set up GitHub Actions: Create a new GitHub Actions workflow file in your repository. This file will define your CI/CD pipeline, which will include building and testing your code, deploying it to Databricks, and running tests in Databricks. You can use the pre-built Databricks Actions available in the GitHub Marketplace, or you can create your own custom Actions.

Configure GitHub Secrets: In order to use the Databricks Actions, you will need to set up some secrets in your GitHub repository, including the Databricks host URL, personal access token, and other credentials.

Create a deployment package: To deploy your code to Databricks, you need to create a deployment package that includes your code and any necessary dependencies. You can use tools like Maven, Gradle, or sbt to create this package.

Set up a Databricks cluster: Create a new Databricks cluster that will be used to run your tests and deploy your code. You can configure the cluster to use the appropriate version of your programming language and any necessary libraries.

Run tests and deploy code: Finally, run your tests and deploy your code to the Databricks cluster using the GitHub Actions workflow. You can use the pre-built Databricks Actions to run tests and deploy code, or you can create your own custom Actions.

By following these steps, you can set up a complete CI/CD pipeline for your Databricks project using GitHub Actions. This will allow you to automate your testing and deployment processes, and ensure that your code is always up-to-date and error-free.

In this workflow, We will have CI.yaml and CD.yaml files that will be called and triggered in a CICD.yaml pipeline. In CICD.yaml we need to call both CI.yaml and CD.yaml so that the tests written as part of in CI.yaml will be run and test results will be published to JUNIT.xml
In this particular Document we are having both CI and CD yaml files are created separately and with CI-CD yaml pipeline we will trigger both CI and CD 
in the CI step we are doing pytest , pylint and sonar test 
In the CD step we deploying notebooks into workspace from the GitHub Repository to Databricks workspace 


Reference link:
https://www.databricks.com/blog/2022/06/02/automate-your-data-and-ml-workflows-with-github-actions-for-databricks.html
https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/ci-cd-github
https://github.com/features/actions

