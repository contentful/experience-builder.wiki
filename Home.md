# Experience Builder SDK

Welcome to the experience-builder wiki!

Experience builder is a new product in development by Contentful. We aim to provide an ability to build new experiences without required coding skills. Developers can set up their page in such a way, which would allow their team mates to make changes to the page without coding skills and without relying on a developer.

**At the moment of writing it is in private testing. Please reach out to us if you are interested to try it out.**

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
* Writing component definitions
* Registering components

Depending on your framework of choice, your configuration will be slightly different, however below you will see a simplified example of the configuration.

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

import { Button, Image } from '../components'

import { buttonComponentDefinition } from '../components/Button'
import { imageComponentDefinition } from '../components/Image'

// register components
defineComponents([
  {
    // component to register
    component: Button,
    // component's definition
    definition: buttonComponentDefinition
  },
  {
    component: Image,
    definition: imageComponentDefinition
  },
  // ... repeat until you register all the necessary component
])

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
