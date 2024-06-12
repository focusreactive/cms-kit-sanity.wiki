# Adding new Content Block to Components Set

This tutorial is for developers who want to create their own Content Blocks

### Expected Outcome

By the end of this tutorial you will create a new Content Block and include it into your project flows

### Estimated Time to Complete

Approximately 20 minutes

### Prerequisites

Before starting this, you have to rollout your system and setup local dev environment. See ["Setting Up the System with CMS-KIT"](https://github.com/focusreactive/cms-kit-sanity/wiki/init_system) tutorial if you haven't done it yet.

You have to have at least one Components Set installed into your project. We assume that you have the [base](https://github.com/focusreactive/cms-kit-sanity/tree/main/src/sets/tw-base) Set and all tasks will be based on that set.

## Steps to Follow

### 1. Setup dependencies for Component Set

A Components Set can come with own dependencies that you need to install separately from the project dependencies.

Note: you need this step only if you haven't it done before

Enter your Set folder `cd src/sets/tw-base`

Install dependencies `pnpm i`

### 2. Add new dummy Content Block from a template

Let's start a new Content Block with a generator help. Your `package.json` in the Set root contains a script for that. Launch it with `pnpm run add:cblock` from the Set root. It will ask you to input the name for your content block and a folder where it will be located.

![Add Content Block](img/add_cblock_generator_cli.png)

As script is finished, start NextJS Dev server with `pnpm run dev` from the project root. Open landing pages list in your Sanity Studio locally - http://localhost:3000/admin/structure/landing. For our purposes let's create a new page where we will work with our new content block. Set title to "Testing page" and slug to "test" on that page.
Let's see what was added by the generator to our project. Find `content` field on the testing page and press "+ Add Template..." button. A panel with all available content blocks and their templates will appear at the right. Scroll them to find the just created block.

![alt text](img/add_cblock_block_in_list.png)

Great! Now we can add this block to our page. Press "Append to content fields" button and wait for a few seconds when the block will appear in the list in your page editor.
Note that the block is already contains demo content that is shown when it on the panel first and then will appear on the page with the same content.

![alt text](img/add_cblock_page_with_block.png)

Let's deep into details about what was added to our code by generator and how can we deal with it.

![alt text](img/add_cblock_changes.png)

#### 2.1 React Component

Fist of all a new folder "NewBlock" was added to `ContentBlocks` folder. It contains everything related to the new block. Open `src/sets/tw-base/ContentBlocks/NewBlock/Component.tsx` in your IDE. You will find `NewBlock` React component inside. It's the place where you define how your Content Block will be rendered on pages and in the "Adding Template" panel in Sanity Studio. Feel free to have fun here and use your favorite React development practices. Organize the code as you see fit, depending on the size of the component and your preferred approach.

#### 2.2 Adapter Functions

Note that we wrap our "NewBlock" component into `withCMS` HOC and pass `sa` function into it. Open `sa-adapters.ts` file and see the code of that function. It has `AdapterFn` type. The purpose of adapter functions is to convert a data fetched from CMS into a React Component props. Why we can't pass data to components directly? Actually we can, but this approach has some advantages:

1. As components from a Components Set are intended to be compatible with different CMSs we have to adapt them to content shapes of these CMSs. Despite we utilize the maximum similar content models for each supported CMS we still can't avoid some tech details leading to slightly different data format. To overcome this difference we split our code into a single reusable React Component and adapter functions that are depend on the CMS.
2. We provide some reusable helper components to handle common cases like Images, Links, Formatted text and so on. To keep components compatible we alternate incoming data into compatible format when we need.
3. You might want to do some preparation work before passing data into component props. For example adapter function is a good place for cleaning steganography markers with `@vercel/stega`.

Notice that p.1 is actually only for reusable Components Sets. If you're working on a project with a specific CMS and don't plan to share your components, feel free to keep the Adapter Function minimal and organize the rest of the code wherever it's most convenient for you.

#### 2.3 Content Block Schema

For each Content Block we have to define its schema - the set of fields of a certain type which will be included into project's content model. When Content Editors work with this block in CMS and edit its content, they see it in a editor which shows fields specified in the Content Block schema. Open `sa-schema.ts` and find `newBlock` - this is the definition of the blocks schema. Note that we use some helpers for creating it.

- defineBlockType - this function defines the schema for content block level.
- `imageWithMetadata.name` - use it when you need to have an field for an image. It has some advantage over the standard `image` field type.
- `customRichText.name` - Formatted text helper field type
- `blockOptions.name` - keep some common Content Block options which you might want to have in your block's schema

Note how we export the schema definition:

```ts
export default [newBlock];
```

this is enough to register this new schema in project's model. Some time you will need to specify additional schemas for your component. Export them as well inside the array:

```ts
export default [newBlock, newBlockCard];
```

#### 2.4 Templates

Templates are predefined content examples for your Content Block. You have to have at least one template that will appear in the "Adding Template" panel in CMS so Content Creators will be able to select it and add to a page. Note that a template rendered by a component is the only mean how Content Creator can recognize and deal with your Content Block. On the other hand this way you providing a visual representation of the real appearance that works better then hundreds of words. We utilizing "Show, don't tell" approach here.

Open `sa-templates.ts` file. You will find two important things here. The template definition object of `SanityTemplate` type where you give a name, title, category to a template and the `newBlockDefaultJSON` JSON file that contains actual data of initial content. We export templates similar way as we do for schemas.

Note that you can and are encouraged to create multiple templates for each Content Block. Have your Content Block different theme appearance, layouts or sub components? Create a template per each edge case and show all possible use cases you're provided. Finally Content Creators can only see the titles and appearance of different blocks and have no idea about what the name of React component rendering it - this is not in their responsibility scope.

We keep JSON files with templates in a separate `templates` folder, but you can follow your preferable approach in organizing your code.

Before continue it's worth noting that now is a good time to `git commit` your current progress.

### 3. Content Block development

Let's go through the major steps of creating a new content block and get familiar with the main aspects and approaches we consider. I'd prefer to create something simple and bright so let's pick one of the awesome Flowbite components compound into blocks. The Flowbite blocks are using the pretty similar concept as we state for our Content Blocks, that's why their blocks are fit very well for our pages.

Take a look at this block https://flowbite.com/blocks/marketing/portfolio/. It has everything we need for our exercise.

![alt text](img/add_cblock_flowbite_block.png)

#### 3.1 Add React Components

You can grab an HTML code of this component and use it in our project. But we need to convert it into React, separate reusable parts, and turn content copies into props. As experienced React developers we can skip that part and jump into a moment where we have already prepared code (of course with ChatGPT help, never try to do it manually).

<details>
    <summary>Converted Block Code</summary>

Resulting React Code:

```ts
import React from 'react';

const defaultCards: SimpleCardProps[] = [
  {
    company: 'Alphabet Inc.',
    title: 'Official website',
    description:
      'Flowbite helps you connect with friends, family and communities of people who share your interests.',
    link: '#',
  },
  {
    company: 'Microsoft Corp.',
    title: 'Management system',
    description:
      'Flowbite helps you connect with friends, family and communities of people who share your interests.',
    link: '#',
  },
  {
    company: 'Adobe Inc.',
    title: 'Logo design',
    description:
      'Flowbite helps you connect with friends, family and communities of people who share your interests.',
    link: '#',
  },
];

const defaultProps: PortfolioBlockProps = {
  _type: 'tw.newBlock',
  title: 'Our work',
  description:
    'Crafted with skill and care to help our clients grow their business!',
  cards: defaultCards,
};

const ArrowIcon: React.FC = () => {
  return (
    <svg
      aria-hidden="true"
      className="w-5 h-5 ml-2 -mr-1"
      xmlns="http://www.w3.org/2000/svg"
      viewBox="0 0 20 20"
      fill="currentColor"
    >
      <path
        fillRule="evenodd"
        d="M12.293 5.293a1 1 0 011.414 0l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-2.293-2.293a1 1 0 010-1.414z"
        clipRule="evenodd"
      />
    </svg>
  );
};

type SimpleCardProps = {
  company: string;
  title: string;
  description: string;
  link: string;
};

const SimpleCard: React.FC<SimpleCardProps> = ({
  company,
  title,
  description,
  link,
}) => {
  return (
    <div className="space-y-4">
      <span className="bg-gray-100 text-gray-900 text-xs font-medium inline-flex items-center px-2.5 py-0.5 rounded dark:bg-gray-700 dark:text-gray-300">
        {company}
      </span>
      <h3 className="text-2xl font-bold leading-tight text-gray-900 dark:text-white">
        {title}
      </h3>
      <p className="text-lg font-normal text-gray-500 dark:text-gray-400">
        {description}
      </p>
      <a
        href={link}
        title=""
        className="text-white bg-primary-700 justify-center hover:bg-primary-800 inline-flex items-center focus:ring-4 focus:outline-none focus:ring-primary-300 font-medium rounded-lg text-sm px-5 py-2.5 text-center dark:bg-primary-600 dark:hover:bg-primary-700 dark:focus:ring-primary-800"
        role="button"
      >
        View case study
        <ArrowIcon />
      </a>
    </div>
  );
};

type PortfolioBlockProps = ContentBlockGeneric & {
  title: string;
  description: string;
  cards: SimpleCardProps[];
};

const NewBlock: React.FC<PortfolioBlockProps> = () => {
  const { title, description, cards } = defaultProps;
  return (
    <section className="bg-white dark:bg-gray-900 antialiased">
      <div className="max-w-screen-xl px-4 py-8 mx-auto lg:px-6 sm:py-16 lg:py-24">
        <div className="max-w-2xl mx-auto text-center">
          <h2 className="text-3xl font-extrabold leading-tight tracking-tight text-gray-900 sm:text-4xl dark:text-white">
            {title}
          </h2>
          <p className="mt-4 text-base font-normal text-gray-500 sm:text-xl dark:text-gray-400">
            {description}
          </p>
        </div>
        <div className="grid grid-cols-1 mt-12 text-center sm:mt-16 gap-x-20 gap-y-12 sm:grid-cols-2 lg:grid-cols-3">
          {cards.map((card, index) => (
            <SimpleCard key={index} {...card} />
          ))}
        </div>
      </div>
    </section>
  );
};

export default withCMS({ sa })(NewBlock);
```

</details>

After we insert this code into our Components.ts file we can open `/test` page in browser again and see the result

![alt text](img/add_cblock_react_component.png)

While this looks great, all content is still hardcoded in the component's file and thus we can't edit it in CMS. Let's fix this in the next step.

#### 3.2 Define the schema

<details>
  <summary>
  Content Block Schema
  </summary>

```ts
import {
  BlockPreview,
  customRichText,
} from '@focus-reactive/cms-kit-sanity/sanity';
import { defineBlockType, defineComponentType } from '../../sa-config';

export const card = defineComponentType(({ df }) => ({
  name: 'card',
  type: 'object',
  title: 'Card',
  fields: [
    df({
      name: 'company',
      type: 'string',
      title: 'Company',
    }),
    df({
      name: 'title',
      type: 'string',
      title: 'Title',
    }),
    df({
      name: 'description',
      type: 'text',
      title: 'Description',
    }),
    df({
      name: 'link',
      type: 'url',
      title: 'Link',
    }),
  ],
}));

export const newBlock = defineBlockType(({ df }) => ({
  name: 'newBlock',
  type: 'object',
  title: 'New Block',
  fields: [
    df({
      name: 'title',
      type: 'string',
      title: 'Title',
    }),
    df({
      name: 'description',
      type: customRichText.name,
      title: 'Description',
    }),
    df({
      name: 'cards',
      type: 'array',
      of: [{ type: card.name }],
      title: 'Cards',
    }),
  ],
  components: { preview: BlockPreview },
  preview: {
    select: {
      customTitle: 'customTitle',
      components: 'components',
      blockOptions: 'blockOptions',
    },
    // @ts-ignore
    prepare({ components, blockOptions, customTitle }) {
      return {
        title: customTitle || 'Page block',
        customTitle,
        components,
        blockOptions,
      };
    },
  },
}));

export default [newBlock, card];
```

</details>
