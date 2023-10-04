Welcome to the experience-builder wiki!

Experience builder is a new product in development by Contentful. We aim to provide an ability to build new experiences without required coding skills. Developers can set up their page in such a way, which would allow their team mates to make changes to the page without coding skills and without relying on a developer.

**At the moment of writing it is in private testing. Please reach out to us if you are interested to try it out.**

You can see an overview of experience builder <a href="https://www.contentful.com/help/experience-builder-best-practices/" target="_blank" rel="noopener noreferrer">in our help center</a>

# Installation

This document contains instruction of how to connect your project to experience builder. If you are interested to learn more about how to configure the experience builder in our Contentful web app, please check <a href="https://contentful.com/developers/docs/tutorials/general/experience-builder/" target="_blank" rel="noopener noreferrer">this tutorial</a> published on our web site.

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
* Writing component definitions
* Registering components

Depending on your framework of choice, your configuration will be slightly different, however below you will see a simplified example of the configuration.

Below you will find step by step explanation of the setup process. If you are looking for complete examples, you can find them [on the dedicated Wiki page](https://github.com/contentful/experience-builder/wiki/Setup-examples)

## Import and configuration of the sdk

With our sdk, you can build an entire page from ground up and make it editable, or you could make a specific part of your page editable, like for example just make a "Hero banner" editable, or a "Contact us" section.

Below you can see an example of the page file rendering an editable section which we will build with experience builder.

```tsx
// pages/[locale]/[slug].tsx

import React from 'react'
import { useRouter } from 'next/router'

import {
  useExperienceBuilder,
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

const Home = () => {
  const router = useRouter();

  // configure the sdk
  const { settings, experience, defineComponents } = useExperienceBuilder({
    client,
    // id of the experience type (content type)
    experienceTypeId: process.env.CTFL_EXPERIENCE_TYPE_ID,
    mode: 'preview'
  })

  return (
    <ExperienceRoot
      experience={experience}
      locale={router.locale}
      slug={router.slug}
    />
  );
}
```

We have defined the editable portion of our page (in this example it is the entire page).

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

To learn more about the component definitions and what features they provide, please refer [to the dedicated page](https://github.com/contentful/experience-builder/wiki/Component-Definition-schema).