Welcome to the experience-builder wiki!

Experience builder is a new product in development by Contentful.

Experience Builder allows you to create experiences, be it a web page, a frontend app or a landing page, using your existing design components.

**At the moment of writing it is in private testing. Please reach out to us if you are interested to try it out.**

You can see an overview of experience builder <a href="https://www.contentful.com/help/experience-builder-best-practices/" target="_blank" rel="noopener noreferrer">in our help center</a>

# Installation

If you would like to go through a guided example of experience builder setup, you can check <a href="https://contentful.com/developers/docs/tutorials/general/experience-builder/" target="_blank" rel="noopener noreferrer">this tutorial</a> published on our web site.

For npm:
```
npm install @contentful/experience-builder -S
```

For yarn:
```
yarn add @contentful/experience-builder
```

# Configuration

The configuration consists of the following steps:
* Import and configuration of the sdk
* Enabling pre-built components
* Using Storybook
* Writing component definitions
* Registering components

Depending on your framework of choice, your configuration will be slightly different, however below you will see a simplified example of the configuration.

Below you will find step by step explanation of the setup process. If you are looking for complete examples, you can find them [on the dedicated Wiki page](https://github.com/contentful/experience-builder/wiki/Setup-examples)

## Import and configuration of the sdk

With our sdk, you can build an entire page from ground up and make it editable, or you could make a specific part of your page editable, like for example just make a "Hero banner" editable, or a "Contact us" section.

Below you can see an example of the page file rendering an editable section which we will build with experience builder.

```tsx
// pages/[locale]/[slug].tsx

import React, { useRef, useEffect } from 'react'
import { useRouter } from 'next/router'

import {
  useFetchExperience,
  ExperienceRoot,
  defineComponents
} from '@contentful/experience-builder'
import { createClient } from 'contentful'

// the file where components are registered. The code is provided further in this document
import '@/registerComponents';

// you can reuse existing contentful client if you already have it in your project
const client = createClient({
  // your space id
  space: process.env.CTFL_SPACE_ID,
  // your environment id
  environment: process.env.CTFL_ENV_ID,
  // Supported values: 'preview.contentful.com' or 'cdn.contentful.com',
  host: process.env.CTFL_API_HOST
  // needs to be preview token if host = 'preview.contentful.com' and delivery token if 'cdn.contentful.com'
  accessToken: process.env.CTFL_TOKEN
});

// example of the experience type id
const experienceTypeId = 'article';

const Home = () => {
  const router = useRouter();
  const hasFetched = useRef(false);

  const { slug, locale } = router;

  // configure the sdk
  const { fetchBySlug, fetchById, experience, isFetching } = useFetchExperience({ client, mode: 'preview' })

  useEffect(() => {
    const asyncFetch = async () => {
       try {
          const experience = await fetchBySlug({ slug, locale, experienceTypeId });

          if (!experience) {
             // handle 404 case
          }
       } catch (e) {
         // handle error
       }
    };

    if (!hasFetched.current) {
      asyncFetch();
      hasFetched.current = true;
    }
  }, [slug, locale]);

  if (!experience) {
    return null;
  }

  return (
    <ExperienceRoot
      experience={experience}
      locale={locale}
    />
  );
}
```

We have defined the editable portion of our page (in this example it is the entire page).

## Enabling pre-built components
If you would like to enable a basic set of atomic components in your application, you can follow [this guide](https://github.com/contentful/experience-builder-toolkit/tree/development/packages/components)

## Using Storybook
If your team uses Storybook, you can follow [this guide](https://github.com/contentful/experience-builder-toolkit/tree/development/packages/storybook-addon) to enable our Experience Builder Storybook plugin.

## Registering components

Now we need to import all the components, which we want to register and write component definitions for them.

To make this part reusable, we will do it in a separate file

```ts
// src/registerComponents.ts

import { defineComponents } from '@contentful/experience-builder'

import { Button, Image } from './components'

import { buttonComponentDefinition } from './components/Button'
import { imageComponentDefinition } from './components/Image'

// register components
defineComponents([
  {
    component: Button,
    definition: buttonComponentDefinition
  },
  {
    component: Image,
    definition: imageComponentDefinition
  }
])
```

Registration is done with the help of a `defineComponents` function which can be imported from our sdk. To learn more about component registration, please check the [dedicated page](https://github.com/contentful/experience-builder/wiki/Component-registration).

As you can see from the code above, for each component, we also import their component definition.

A component definition is a javascript object which describes which properties a component supports, their data type, as well as extra options  for structure and better UX in the experience builder.

Below you can see an example of a component definition for an Image component and the corresponding react component

```ts
// src/components/Image.tsx

import React from 'react';

import type { ComponentDefinition } from '@contentful/experience-builder';

export const imageComponentDefinition: ComponentDefinition = {
  id: 'Image',
  name: 'Image',
  category: 'Components',
  variables: {
    imageUrl: {
      displayName: 'ImageUrl',
      type: 'Text',
      defaultValue: 'https://picsum.photos/500',
    },
    width: {
      displayName: 'Width',
      type: 'Number',
      defaultValue: 500,
      group: 'style'
    },
    height: {
      displayName: 'Height',
      type: 'Number',
      defaultValue: 500,
      group: 'style',
    },
    altText: {
      type: 'Text',
      displayName: 'Alt Text',
      defaultValue: 'value2',
      group: 'style',
      // restricts the values to the pre-defined list of options
      validations: {
        in: [
          { value: 'value1', displayName: 'Parrots' },
          { value: 'value2', displayName: 'Alpaca' }
        ]
      }
    }
  }
}

type ImageProps = {
  imageUrl: string;
  className?: string;
  width?: number;
  height?: number;
  altText?: string;
}

export const Image = ({
  imageUrl,
  width = 500,
  height = 500,
  altText,
  className,
  ...ctflProps,
}: ImageProps) => {
  return (
    <img
      className={className}
      src={imageUrl}
      alt={altText}
      width={width}
      height={height}
      {...ctflProps}
    />
  );
}
```

To learn more about the component definitions and what features they provide, please refer to the [Component Definition schema](https://github.com/contentful/experience-builder/wiki/Component-Definition-schema).

## Registering design tokens

Design tokens allow you to easily manage and use consistent design values throughout Experience Builder.

To use design tokens, update to `@contentful/experience-builder` version `4.0.0-alpha.4` or later.

To register design tokens, import the `defineDesignTokens` function and provide your design tokens definition.

Below you can see an example of a design tokens definition:

```ts
import { defineDesignTokens } from '@contentful/experience-builder';

// register design tokens
defineDesignTokens({
  spacing: { XS: '4px', S: '16px', M: '32px', L: '64px', XL: '128px' },
  sizing: { XS: '16px', S: '100px', M: '300px', L: '600px', XL: '1024px' },
  color: { Slate: '#94a3b8', Azure: 'azure', Orange: '#fdba74', Blue: '#0000ff' },
  border: {
    Azure: { width: '1px', style: 'outside', color: 'azure' },
    Hero: { width: '2px', style: 'outside', color: '#ffaabb' },
    Card: { width: '1px', style: 'inside', color: '#ffccbb' },
    Carousel: { width: '2px', style: 'outside', color: 'rgba(30, 25, 25, 0.75)' },
  },
  fontSize: { XS: '12px', SM: '14px', MD: '16px', LG: '24px', XL: '32px' },
  lineHeight: { XS: '1', SM: '1.25', MD: '1.5', LG: '200%' },
  letterSpacing: { None: '0', XS: '0.05em', SM: '0.1em', MD: '0.15em', LG: '0.2em' },
  textColor: { Dark: '#1a1a1a', Light: '#efefef', Slate: '#94a3b8' },
});
```

To learn more about the design tokens, please refer to the [Design Tokens Definition schema](https://github.com/contentful/experience-builder/wiki/Design-Tokens#design-tokens-definition-schema).
