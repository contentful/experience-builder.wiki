Welcome to the Studio Experiences wiki!

Studio Experiences is a new product in development by Contentful.

Studio Experiences allows you to create an experience, be it a web page, a
frontend app or a landing page, using your existing design components.

**At the moment of writing it is in private testing. Please reach out to us if
you are interested to try it out.**

You can see an overview of Studio Experiences
<a href="https://www.contentful.com/help/experience-builder-best-practices/" target="_blank" rel="noopener noreferrer">in
our help center</a>

# Installation

If you would like to go through a guided example of Studio Experiences setup,
you can check
<a href="https://contentful.com/developers/docs/tutorials/general/experience-builder/" target="_blank" rel="noopener noreferrer">this
tutorial</a> published on our web site.

For npm:

```
npm install @contentful/experiences-sdk-react -S
```

For yarn:

```
yarn add @contentful/experiences-sdk-react
```

# Usage

To use Studio Experiences, you will need to follow these steps:

- [Create your component](#create-your-component)
- [Register your component](#register-your-component)
- [Create a Contentful client](#create-a-contentful-client)
- [Fetch and display the experience](#fetch-and-display-the-experience)
- [Display the experience](#display-the-experience)
<!-- * Using Storybook -->

## Create your component

In this example, we will create a "Button" component. The component will be a
simple React component which will render a button with some text. 

We'll be using TypeScript in all our examples, but you could use JavaScript as well.

```tsx
import React from 'react';

interface ButtonComponentProps {
  text: string;
}

export const ButtonComponent: React.FC<ButtonComponentProps> = ({ text }) => {
  return { text };
};
```

## Register your component

Next, your component needs to be registered with the Experiences SDK. This is
done with the help of the `defineComponents` function which can be imported from
the `@contentful/experiences-sdk-react` package. We suggest registering your
components once at the startup of your application; for example in the
**index.tsx** (or like) file.

```tsx
import { defineComponents } from '@contentful/experiences-sdk-react';
import { Button } from './components/Button';

defineComponents([
  {
    component: Button,
    definition: {
      id: 'button',
      name: 'Button',
      category: 'Custom Components',
      variables: {
        text: {
          displayName: 'Text',
          type: 'Text',
          defaultValue: 'Click me!',
        },
      },
    },
  },
]);
```

Above, we register the `Button` component and provide a component definition
that Studio Experiences will use to help you configure the component in the
editor. In the component definition, we specify the `id` and `name` of the
component, the `category` (where it will display in the components area), and
the `variables` it supports. We configure the `text` variable to be of type
`Text` and provide a default value. This variable will be editable in the Studio
Experience, and the value of it is passed to the `Button` component as a prop.

To learn more about the component definitions and what features they provide,
please refer to the
[Component Definition schema](https://github.com/contentful/experience-builder/wiki/Component-Definition-schema).

## Create a Contentful client

To fetch the experience, you will need to create a Contentful client which
requires a few variables to initialize. We'll pull these variables from
environment variables here in this example. Refer to your framework for more
info on how to use environment variables from within it.

For more info on using the Contentful SDK and how get access to the variables
needed, please refer to the
[Contentful SDK documentation](https://www.contentful.com/developers/docs/javascript/tutorials/using-js-cda-sdk/).

```tsx
import { createClient } from 'contentful';

const client = createClient({
  // your space id
  space: process.env.CTFL_SPACE_ID,
  // your environment id
  environment: process.env.CTFL_ENV_ID,
  // Supported values: 'preview.contentful.com' or 'cdn.contentful.com',
  host: process.env.CTFL_API_HOST
  // needs to be access token if host = 'cdn.contentful.com' and preview token if 'preview.contentful.com'
  accessToken: process.env.CTFL_TOKEN
});
```

We recommend creating the client only once in your application and reusing it
across the different components that use Experiences.

## Fetch and display the experience

Now that we have our client, we can use it to fetch the experience. We will use
the `useFetchBySlug` hook from the `@contentful/experiences-sdk-react` package to
fetch the experience by its slug (configured in the settings tab for the
experience). This hook will return the experience and a few other properties
that we can use to display the experience.

```tsx
import React from 'react';
import { ExperienceRoot, useFetchBySlug } from '@contentful/experiences-sdk-react';
import { client } from './contentfulClient'; //Client created from the previous step
const experienceTypeId = process.env.CTFL_EXPERIENCE_TYPE_ID; //Content type id for the experience
const localeCode = 'en-US'; //Locale code for the experience (could be dynamic)

const MyComponent = () => {
  const { experience, isLoading, error } = useFetchBySlug({
    client,
    slug: 'homePage', //Could be fetched from the url,
    experienceTypeId,
    localeCode,
  });

  // handle loading and error states
  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return <ExperienceRoot experience={experience} locale={localeCode} />;
};
```

> There is a `useFetchById` hook as well if you need to fetch an experience by
> its id.

## Registering design tokens

Design tokens allow you to easily manage and use consistent design values
throughout Studio Experiences.

To use design tokens, update to `@contentful/experiences-sdk-react` version
`4.0.0-alpha.4` or later.

To register design tokens, import the `defineDesignTokens` function and provide
your design tokens definition.

Below you can see an example of a design tokens definition:

```ts
import { defineDesignTokens } from '@contentful/experiences-sdk-react';

// register design tokens
defineDesignTokens({
  spacing: { XS: '4px', S: '16px', M: '32px', L: '64px', XL: '128px' },
  sizing: { XS: '16px', S: '100px', M: '300px', L: '600px', XL: '1024px' },
  color: {
    Slate: '#94a3b8',
    Azure: 'azure',
    Orange: '#fdba74',
    Blue: '#0000ff',
  },
  border: {
    Azure: { width: '1px', style: 'solid', color: 'azure' },
    Hero: { width: '2px', style: 'dashed', color: '#ffaabb' },
    Card: { width: '1px', style: 'solid', color: '#ffccbb' },
    Carousel: { width: '2px', style: 'dotted', color: 'rgba(30, 25, 25, 0.75)' },
  },
  fontSize: { XS: '12px', SM: '14px', MD: '16px', LG: '24px', XL: '32px' },
  lineHeight: { XS: '1', SM: '1.25', MD: '1.5', LG: '200%' },
  letterSpacing: {
    None: '0',
    XS: '0.05em',
    SM: '0.1em',
    MD: '0.15em',
    LG: '0.2em',
  },
  textColor: { Dark: '#1a1a1a', Light: '#efefef', Slate: '#94a3b8' },
});
```

To learn more about the design tokens, please refer to the
[Design Tokens Definition schema](https://github.com/contentful/experience-builder/wiki/Design-Tokens#design-tokens-definition-schema).
