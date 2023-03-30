Overview:
 This Document gives you guidelines and best practices to implement Continuous integration and Continuous Deployment using GitHub Actions for Mars-ODDA-Devops/Reference-implementation-databricks. 

Goals:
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

In this particular Document we are having both CI and CD yaml files are created separately and with CI-CD yaml pipeline we will trigger both CI and CD 
in the CI step we are doing pytest , pylint and sonar test 
In the CD step we deploying notebooks into workspace from the GitHub Repository to Databricks workspace 


Reference link:
https://www.databricks.com/blog/2022/06/02/automate-your-data-and-ml-workflows-with-github-actions-for-databricks.html
https://learn.microsoft.com/en-us/azure/databricks/dev-tools/ci-cd/ci-cd-github

