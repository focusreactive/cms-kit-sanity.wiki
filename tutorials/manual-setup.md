# Manual System Setup

This guide will pass you through the setup steps to prepare production and dev environments for your project.

Note: You can do the same steps automatically with our `rollout` script. This is the recommended way to setup the system. See the dedicated [tutorial](init_system) for that.

Here we will go through the same steps but manually. While it's more time consuming process, it can give you more control and confident of the process. This guide is assumed more experienced level of developers then in automatic mode, in case of issues it's recommended to read services documentation of look for a community knowledge

### Expected Outcome

By the end of this tutorial, you will have a production-ready system, assembled from the following components:

- A GitHub repository containing your project code
- A Sanity project for content hosting
- A Vercel project for deploying your app and Sanity Studio

### Estimated Time to Complete

20 minutes

### Prerequisites

On your local machine:

- **Node.js**: Version 20.0 or higher is required. Version 20 is recommended (any minor version)
- **PNPM**: Version 9 of [PNPM](https://pnpm.io/) is required. Check it with `pnpm i`

Note: we will create accounts and setup projects on Vercel, Sanity, and Github. You can use your own existing accounts for that. Note that all using services provides free plans which are enough for our initial setup. You don't need to switch to payment accounts/plans until it's required by your project grows

## Steps to Follow

### 1. Create and setup accounts

Note: you're likely already have everything setup. In this case you don't need to repeat such steps. But please go through all steps of this part to ensure you don't have anything missed.

Please login or register into the following services:

- [] [GitHub](https://github.com/)
- [] [Vercel](https://vercel.com/)
- [] [Sanity](https://www.sanity.io/)

As you done. Let's check some settings that we will need on the next steps.

#### 1.1. Connect your Vercel account with your Github account.

Open this page https://vercel.com/account/authentication

![alt text](img/manual_setup_vercel_connect.png)

Click on "Github" button and follow instructions on the page

#### 1.2. Create CMS-KIT Repo from the template

Open https://github.com/focusreactive/cms-kit-sanity and use "use this template" button to create a new repo for your project. Name it as you wish. You can create it as your own repo or under Github org.

![alt text](manual_setup_create_repo.png)

#### 1.3. Install Vercel App on your Github account

Open https://github.com/apps/vercel

![alt text](img/manual_setup_github_app.png)

Press "Configure" button. Select you personal account or an organization where you created the repository on the previous step. Give access to that project repository or to all repositories.

### 2. Vercel settings

Create a new project on Vercel and connect it with your repository on Github.

Setup env variables with values from the follow up steps:

```
NEXT_PUBLIC_SANITY_PROJECT_ID
NEXT_PUBLIC_SANITY_DATASET
NEXT_PUBLIC_READ_TOKEN
REPO_ID
REPO_PROD_BRANCH
REPO_TYPE
VERCEL_PERSONAL_AUTH_TOKEN
VERCEL_FR_TEAM_ID
ROLL_OUT_API_TOKEN
SANITY_STUDIO_URL
NEXT_PUBLIC_PREVIEW_URL
```

Prepare your Vercel Personal Token. Get it on this page https://vercel.com/account/tokens

### 3. Sanity settings

Create a new project in Sanity. Make sure you have at least one dataset created. Typically it's "production" dataset.

Go to API settings and add a GROQ-powered webhook:

**URL**: `https://{your vercel project name}.app/api/roll-out/deploy`
**Trigger on**: "Create", "Update", "Delete"
**Dataset**: all datasets
**HTTP Headers**: Name `Authorization`, Value `Bearer {your vercel personal token}`

Go to API settings and specify the following CORS origins:

`http://localhost:3000`

`https://{your vercel project name}.vercel.app`

allow Credentials for all URLs

Go to API settings and specify and generate preview read token. with Viewer permissions

### 4. Local setup

Git clone your project.

Install dependencies with `pnpm i`

Specify env variables in `.env` file:

```
ROLL_OUT_API_TOKEN
NEXT_PUBLIC_SANITY_DATASET
NEXT_PUBLIC_SANITY_PROJECT_ID
NEXT_PUBLIC_READ_TOKEN
```

Login to Vercel with `pnpm vercel login`

Link your project with Vercel with `pnpm vercel link`

Login to Sanity with `pnpm sanity login`

Upload initial content damp to Sanity dataset with `pnpm sanity dataset import initial-data.tar.gz`

Build the project with `pnpm run build`

Now you can launch the production version locally with `pnpm start` or  run a dev server with `pnpm run dev`

## Summary

In this tutorial, you have successfully set up a production-ready system for our Headless CMS based project. Here's what we've accomplished:

- Created a GitHub repository containing your project code.
- Set up a Sanity project for content hosting.
- Configured a Vercel project for deploying your app and Sanity Studio.
- Connected these services to ensure seamless deployment and content management.
- Learned how to work with Sanity Studio to manage and edit content.
- Explored how to add content blocks and use the visual editor in Sanity Studio.
- Set up a local development environment for ongoing development and testing.

With this setup, you can efficiently manage your content, make updates, and deploy your application with ease. You're now ready to start building and managing your website.


