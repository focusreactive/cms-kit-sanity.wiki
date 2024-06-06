
# Setting Up the System with CMS-KIT

Welcome to the first tutorial! In this guide, you will learn how to set up the initial system.

### Expected Outcome

By the end of this tutorial, you will have a production-ready system, assembled from the following components:

- A GitHub repository containing your project code
- A Sanity project for content hosting
- A Vercel project for deploying your app and Sanity Studio

From this point forward, you will have complete ownership of all projects and accounts.

### Estimated Time to Complete

Approximately 5 minutes

### Prerequisites

Before starting, ensure you have the following:

- Registered and logged in to your [GitHub](https://github.com/), [Vercel](https://vercel.com/), and [Sanity](https://www.sanity.io/) accounts.
- Basic knowledge of web development and a suitable development environment.

All services offer free plans sufficient for the initial setup.

- **Node.js**: Version 20.0 or higher is required.
- **PNPM**: This tutorial uses the [PNPM](https://pnpm.io/) package manager, but you can use your preferred package manager if desired. Refer to your package manager's documentation if you encounter any issues.

## Steps to Follow

### 1. Create Your Own Repository on GitHub

Open the [CMS-KIT-Sanity](https://github.com/focusreactive/cms-kit-sanity) public template on GitHub. Create your own repository based on this template using the "Use this template" dropdown in the toolbar. Select "Create a new repository."

*Use this template dropdown (Image 1)*

![Use this template dropdown](img/init_system_template_dropdown.png)

You will be directed to a page where you can specify the details for creating the repository. Enter the name and the organization/owner of the repository. Choose whether you want this project to be public or private. Typically, you only need to include the default branch.

*Creating repository page (Image 2)*

![Creating repository page](img/init_system_create_repo.png)

Once this step is complete, a new repository will be created. Additionally, an initial GitHub action will be triggered automatically. You will see a yellow dot next to the "Initial commit" label.

*New repository (Image 3)*

![New repository](img/init_system_new_repo.png)

This GitHub action collects the initial repository credentials and places them into a `.env.initial` file in the project's root. This file contains environment variables specifying repository details that we will need in the next step.

```env
REPO_ID=810343920
REPO_NAME=usulpro/my-hcms-based-project
MAX_NUMBER_OF_PROJECTS=7
REPO_PROD_BRANCH=main
```

Open the "Actions" menu in the toolbar of your repository. Wait a few seconds until both steps are finished (green checkboxes indicate that the step is completed).
Once done, you are ready to clone this project to your machine and start the rollout process.

### 2. Clone the Project to Your Local Development Environment

Retrieve the repository remote URL from the "< > Code" dropdown and `git clone` the project locally (or use your preferred method).
Navigate to the project folder with `cd your_project_name` and install the dependencies by running `pnpm i` in the project root.

### 3. Rollout the System

Run `pnpm run rollout` in your terminal to start the CLI tool, which will guide you through the system initialization process. Follow the instructions and answer the questions carefully. The rollout process includes several steps, beginning with entering your credentials to populate the `.env` file in your project root.

*Rollout CLI (Image 4)*

![Rollout CLI](img/init_system_rollout_cli.png)

The tool will prompt you to create authentication tokens for Vercel and Sanity. Refer to the terminal instructions for details. If you need to restart the process, the tool will detect existing tokens in your `.env` file and offer to use them or allow you to input new ones.

Once all variables in the `.env` file are specified, the CLI tool will send requests to create new projects on your behalf in Vercel and Sanity. After the projects are created, it will configure and set up:

- Environment variables in the Vercel project
- Connect the Vercel project with your GitHub repository to rebuild the hosted project on commits to the main branch
- Set up a webhook in Sanity to trigger rebuilds on Vercel when public content changes
- Add the Vercel deploy URL to Sanity CORS settings
- Create a preview token in the Sanity project
- Upload initial content matching the project's content model to the production dataset on Sanity
- Other minor settings

The final step initiates a deploy on your Vercel project, so within a few minutes, you will be able to access the initial pages of your website and enter the Sanity studio.

Additionally, you will have a configured local development environment. When the Sanity project is created, you will receive an email invitation to your project.

### 4. Open and Inspect Project Settings

#### Sanity Project Settings

Open and inspect the project settings in your Sanity account.

*Sanity project settings (Image 5)*

![Sanity project settings](img/init_system_sanity_settings.png)

Add an additional CORS origin: `http://localhost:3000`, and allow credentials.

#### Vercel Project Settings

Open and inspect the created project on Vercel.

*Vercel project settings (Image 6)*

![Vercel project settings](img/init_system_vercel_settings.png)

Once the initial deploy is complete, click the "Visit" button to open your website in a new tab.

Your Sanity studio will be deployed under the `/admin` route of your website URL, e.g., `https://oleg-kit-demo3.vercel.app/admin` in this example. Open your Sanity studio and log in using the same account credentials as used for Sanity project settings.

As you open it, you will see available content types in the first column. "Landing" and "Author" might be the first document types you want to inspect. They contain some pre-defined documents to help you start working comfortably with the project.

### 5. Working with Content in Sanity Studio

Select "landing" in the first column. You will see an initial list of pre-created pages. Select any page, and its content will appear on the right side of the editor. Feel free to edit any value. For example, open the page titled "CMS-KIT-SANITY" (the home page). Locate the "title" field with the value "CMS-KIT-SANITY" and change it to something personal.

*Editing document (Image 7)*

![Editing document](img/init_system_landing_document.png)

Open the "used on one page" dropdown and select an item from the list. You will be redirected to the Presentation tool, where you can live preview the editing page and visually select elements to edit them.

*Live Preview (Image 8)*

![Live Preview](img/init_system_presentation_tool.png)

Here, you can preview your page changes immediately as you edit content in the right-hand form. Note the blue bar that appears around the content when your mouse hovers over it. Click on it when you see the blue bar, and the content editor will open and scroll to the field containing that exact content. Editing is simple and intuitive, even with nested arrays and objects.

*Visual Editing (Image 9)*

![Visual Editing](img/init_system_visual_editing.gif)


### Adding Content Blocks with Visual Blocks Selector

Go back to the structure tool and select your home page again. The editor allows you to group document fields by tags to simplify access to different types of fields. You should see tags like `All fields`, `Content`, and `SEO`.
Select the `Content` tag. You will see a "content" field with an array of content blocks. Click the "Add Template..." button under it. This will open the template selector panel on the right.

*Template Selector (Image 10)*

![Template Selector](img/init_system_template_selector.png)

