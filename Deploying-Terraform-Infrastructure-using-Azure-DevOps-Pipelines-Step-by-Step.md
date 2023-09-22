Azure DevOps is a hosted service to deploy CI/CD pipelines and today we are going to create a pipeline to deploy a Terraform configuration using an Azure DevOps pipeline.

In this story, we will take a look at a step by step procedure to have our Azure DevOps Pipelines ready in few minutes.

Check the [Advanced version](https://medium.com/@gmusumeci/deploying-terraform-infrastructure-using-azure-devops-pipelines-step-by-step-advanced-1281b4ee15d1) of this story, with more detail, including how to use Git to update Azure DevOps Repos.

If you are interested to deploy GCP Infrastructure with Terraform using Azure DevOps read [Deploying GCP Infrastructure using Terraform and Azure DevOps Pipelines Step by Step](https://medium.com/@gmusumeci/deploying-gcp-infrastructure-using-terraform-and-azure-devops-pipelines-step-by-step-6180ad90b333)

    Note May 2020: the Terraform code was updated to AzureRM v2.x

1. Prerequisites

This is the list of prerequisites required to create a DevOps pipeline:

    Azure Subscription: If we don’t have an Azure subscription, we can create a free account at https://azure.microsoft.com/ before we start.
    Azure Service Principal: is an identity used to authenticate to Azure. Below are the instructions to create one.
    Azure Remote Backend for Terraform: we will store our Terraform state file in a remote backend location. We will need a Resource Group, Azure Storage Account and a Container. We can create the Remote Backend in advance (more info below) or let the Release Pipeline create one.
    Azure DevOps Account: we need an Azure DevOps account because is a separate service from the Azure cloud.

1.1. Creating a Service Principal and a Client Secret

Using a Service Principal, also known as SPN, is a best practice for DevOps or CI/CD environments.

First, we need to authenticate to Azure. To authenticate using Azure CLI, we type:

az login

The process will launch the browser and after the authentication is complete we are ready to go.