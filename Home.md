# CMS-KIT-Sanity

CMS is the collection of ideas and their tech implementations to change how we develop modern marketing and eCommerce websites. What it includes:

- **Boilerplate**. Contains all necessary customizations and integrations for seamless interaction with Headless CMS.
- **Auto Deployment**. Automatically set up accounts in Headless CMS and hosting on Vercel. Connect everything to each other, and to the repository on GitHub. Set environment variables, connect webhooks, and upload initial demo content.
- **CMS Setup**. This contains the necessary plugins and settings for CMS. It generates a content model based on available components. It deeply integrates the Components Set with CMS for the best editorial experience.
- **Components set**. Adds a starter components kit with everything you need for integration with CMS and further development of your project.
- Project **Structure** and development **guidelines**. The project is aimed at long-term development and provides everything necessary for scaling and adding new features. It does not restrict developers in their intentions but gently encourages developers on how to develop and model new components quickly

## For who?

- **Developers**. Can quickly start the project in minutes and go fast in component development.
- **Content Editors**. Intuitive navigation and visual preview of what they're creating.
- **Project managers**. Can test the system without developers (see one-click rollout).
- **Teams**. Develop content and new features in parallel. Fast time to market.

## What is inside?

This project is a first integration of CMS-KIT with a specific Headless CMS.

- NextJS with app router. The best option for static and dynamic content rendering. Highly optimized for SEO and Performance.
- Live preview, Visual Editing, and Template rendering.
- Tailwind-styled Components Set based on [Flowbite blocks](https://flowbite.com/blocks/).
- Auto rollout for Vercel and Sanity accounts.
- Templates selector plugin for Sanity Studio.
- Initial content example.
- Typescript

## Quick start

There three different ways to start and setup the project. We assume the following options:

- For **non-tech** roles: [Demo setup](demo-setup) - approx 1 minute to get. This one is good for non-tech people or for those who just want to quickly get look and feel of CMS-KIT-Sanity. It provides a personal setup but under FocusReactive orgs. Nevertheless staring this way you can switch later to a full-featured system setup. See details in the [documentation](demo-setup).
- For **developers**: [Auto rollout](./init_system.md) - approx 10 minutes to complete. The recommended way where you're using the `rollout` script to create and configure projects in semi-automatic mode, following CLI prompts and guides.
- For **experienced developers**: [Manual setup](manual-setup) - approx 30 minutes to complete. Follow this guide if you prefer a full control and understanding of your system. Good for experienced engineers.

## Documentation

- [Components Set](component-sets)
- [Content Block](content-blocks)

## Related resources

**GitHub Repositories**

- https://github.com/focusreactive/cms-kit - CMS-KIT Core
- https://github.com/focusreactive/cms-kit-sanity - CMS-KIT-Sanity starting template

**NPM Packages**

- [@focus-reactive/cms-kit](https://www.npmjs.com/package/@focus-reactive/cms-kit) CMS-KIT core package
- [@focus-reactive/cms-kit-sanity](https://www.npmjs.com/package/@focus-reactive/cms-kit-sanity) CMS-KIT-Sanity helper package

**Read**

https://focusreactive.com/cms-kit-focusreactive/
[Blog post](https://focusreactive.com/cms-kit-sanity-intro/)

**Flowbite**

https://flowbite.com/blocks/ - Flowbite blocks library
https://flowbite.com/pro/ - Flowbite Pro license

**Sanity**

https://www.sanity.com/
[documentation](https://www.sanity.io/docs)
