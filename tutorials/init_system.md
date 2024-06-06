# Init the system with CMS-KIT

This is the first tutorial and it will pass you through the process of initial system setup.

### Result after passing:

As a result you will have a ready for production system assembled from your own parts freshly created on the following services:

- Github repository with the project code
- Sanity project for hosting your content
- Vercel project for hosting your app and Sanity Studio

All projects and accounts belong to you since that moment

### Time to complete

5 minutes

### prerequisites

You need to login/register [Github](https://github.com/), [Vercel](https://vercel.com/), and [Sanity](https://www.sanity.io/) accounts. Basic web dev knowledge and environment is required. Note that free plans on all services are available and they're enough for launching the system initially.
You need NodeJS at least v20.0 to work with this project.
[PNPM](https://pnpm.io/) package manager is used and tested for this project, but you can go with your own one if prefer. Follow your package manager documentation in case of issues.

## Steps to do

### 1 Create own repo on Github

Open [CMS-KIT-Sanity](https://github.com/focusreactive/cms-kit-sanity) public template on Github. Create own repository based on this template with the "Use this template" dropdown on a toolbar. Select "Create a new repository".

![Use this template dropdown](img/init_system_template_dropdown.png)

You will see the page where you can specify details about creating repository. Specify the name and the organization/owner of creating repo. Select do you want to be this project public or prefer to keep it private. Typically you don't need to include other branches rather than the default one.

![creating repo page](img/init_system_create_repo.png)

As you complete this step the new repo will be created. Also as the repo is created the initial Github action will trigger automatically. You can see a yellow dot near the "Initial commit" label.

![new fresh repo](img/init_system_new_repo.png)

This Github action collects the initial repo credentials and put them into `.env.initial` file in the project's root. This file contains environment variables specifying repository details, that we will need on the next step.

```env
REPO_ID=810343920
REPO_NAME=usulpro/my-hcms-based-project
MAX_NUMBER_OF_PROJECTS=7
REPO_PROD_BRANCH=main
```

Open "Actions" menu in toolbar of your repository. And wait some seconds till both steps finished (green checkboxes indicates that step is completed).
When it's done, you're ready to clone this project to your machine and start rolling out the system.

### 2 Clone the project to your local dev

Get the repo remote URL from the "< > Code" dropdown and `git clone` the project locally (or do it your preferable way).
Enter the project folder `cd your_project_name` and launch `pnpm i` in the project root to install dependencies.

### 3 Rollout the system

Type `pnpm run rollout` in your terminal to start CLI tool that will pass you through the process of system initialization. Read questions and follow instructions carefully. Rollout process contains a list of steps starting from where you have to input your credentials to fill the `.env` file in your project root.

![Rollout CLI](img/init_system_rollout_cli.png)

It will ask you to create auth tokens for Vercel and Sanity. See details in instructions in your terminal. If you have to break the process and start again, the tool will see tokens in your `.env` file and offer you to use existing values it or input new ones.
As all variables in the `.env` file are specified the CLI tool will send requests to create new projects behalf you in Vercel and Sanity. After projects are created it will specify and setup:

- env variables in Vercel project
- connects Vercel project with your Github repo to rebuild the hosted project on commits to main branch
- setup web hook in Sanity to trigger rebuild on Vercel project on public content changes
- add Vercel deploy URL to Sanity CORS settings
- creates preview token in Sanity project
- uploads initial content matching the project's content model to production dataset on Sanity
- other minor settings
- the last step - it starts a deploy on your Vercel project so in a few minutes you will be able to open the initial pages of your website and enter Sanity studio.

Also as a result you have a configured local dev mode on your machine. When Sanity project is created you will receive a email with invitation to your project.

Open & inspect project settings in your Sanity account.

![Sanity project settings](img/init_system_sanity_settings.png)

Add one more CORS origin http://localhost:3000, allow credentials.

Open & inspect created project on Vercel

![Vercel project settings](img/init_system_vercel_settings.png)

When the first deploy is done, you will be able to press "Visit" button and open your website in the new tab.

Your Sanity studio is deployed under `/admin` route of your website URL, e.g. `https://oleg-kit-demo3.vercel.app/admin` in my case. Open your sanity studio. You will be asked to login. Use the same account as you logged into Sanity project settings.

![Sanity Studio](img/init_system_sanity_studio.png)

As you open it, you will see available content types in the first column. "Landing" and "Author" is might be the first document types you would like to inspect. They contain some pre-defined documents for you to start working more comfortable with the project.

### Play with a content in Sanity studio

Select "landing" in the first column. You will see the initial list of pre-created pages. Select any page - you will the the page content at the right side in the editor. Fill free to edit any value. For example open the page with a title "CMS-KIT-SANITY" - this is a home page. Find the "title" field with the "CMS-KIT-SANITY" value. Change it to something personal.

![Editing document](img/init_system_landing_document.png)

Open "used on one page" dropdown and select the item in the list. You will be redirected to Presentation tool where you can live preview the editing page and visually select elements to edit them.

![Live Preview](img/init_system_presentation_tool.png)

Here you can preview your page changes immediately as you edit content in the right hand form.
Note a blue bar appearing around a content when your mouse hovers on it. Click on it when you see a blue bar - the content editor will open and scroll the field containing that exact content. Easy-peasy - now you can edit it and see the results. It works perfect even with nested arrays and objects.

![Visual Editing](img/init_system_visual_editing.gif)

Go back to the structure tool and select your home page again. Editor allow to group your document fields by tags to simplify access to different kind of fields. You should see `All fields`, `Content`, and `SEO` tags.
Select `Content` tag. You will see a "content" field with array of content blocks. Press "Add Template..." button under it. It will open template selector panel at the right.

![Template Selector](img/init_system_template_selector.png)
