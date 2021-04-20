# Overview

To rapidly deploy the sample test game to your Azure App Service website follow the [setup steps](#setup-steps).

## Prerequisites

Using the [Getting Started](./Getting-Started) guide ensure you hav the following

1. A GitHub subscription
2. An Azure subscription

## Setup Steps

To complete this section you will need to 

1. Copy GitHub Template - Create a new repository in your GitHub account based on a copy of arcade-docs.

2. Create Azure App Service - Create a website to host your game

3. Add GitHub repository secret - Setup publishing profile to update your webapp

4. Deploy first release - Update the website with test application

## Copy GitHub Template

To deploy the sample test application

1. Open [https://github.com/Grant-Archibald-MS/arcade-docs](https://github.com/Grant-Archibald-MS/arcade-docs) in a separate tab

2. Click on user this template

   ![Use This Template](./images/use-this-template.png)

3. Complete the template to create a private copy of the sample repository in your GitHub account.

   ![Use Template](./images/use-template.png)

4. Select **arcade** as Repository name

5. Select **Create repository from template**

NOTES:
1. More information on what GitHub repositories are is on [About Repositories](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/about-repositories)

## Create Azure App Service

To create a website to host your game

1. Open https://shell.azure.com

2. Select PowerShell shell type

3. Upload new setup script

```
https://raw.githubusercontent.com/Grant-Archibald-MS/arcade-docs/main/game-deploy.ps1
```

4. Create web application

```
.\game-deploy.ps1
```

NOTES:
1. If you have more than one subscription check active subscription

    ```
    az account list --output table
    ```

2. If required update your default subscription

    ```
    az account set --subscription "My Demos"
    ```

## Add GitHub repository secret

1. Open the created GitHub project settings

```
https://github.com/your-github-user-name-here/arcade/secrets/actions
```

    NOTES:
    1. Replace **your-github-user-name-here** with your user name

2. Select **New repository secret**

![Actipn Secrets](./images/action-secrets.png)

3. Add Secret with name **AZUREWEBAPPPUBLISHPROFILE**

![New Secret](./images/new-secret.png)

4. Copy and paste publishing profile from Step (4) above

4. Select **Add secret**

## Deploy First Release

To deploy your first Release

1. Got to releases for your repository e.g.

```
https://github.com/Grant-Archibald-MS/arcade/releases
```

2. Click Create a new Release

![Create New Release](./images/create-new-release.png)

3. Create a new release

![Create New Release](./images/new-release.jpg)

4. Enter a version e.g. v1.0

5. Publish release