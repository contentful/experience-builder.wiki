## Component Requirements

In order to fully support Experiences, your registered components must match the following requirements:
* Handle `className` property, to enable Experiences to apply styles to the instance of a registered component
* Handle `onMouseDown`, `onClick` props. Experiences prevents native click events (to avoid unnecessary redirects)
* Handle the following props which enable canvas interactions to function properly:
  - `data-cf-node-id`
  - `data-cf-node-block-id`
  - `data-cf-node-block-type`

As we develop this product, the list of required props might change, so it is recommended to register components that support `props spreading` as in the example below (`expBuilderProps`):

```tsx
import React, { ReactNode } from 'react';

type AnchorProps = {
  href: string;
  rel?: string;
  target?: string;
  chilren: ReactNode
};

export const Anchor = ({ href, rel, target = '_self', children, ...expBuilderProps }: AnchorProps) => {
  return (
    <a href={href} rel={rel} target={target} {...expBuilderProps}>
       {children}
    </a>
  );
}
```

## Component Registration

Component registration consists of 2 steps:
* writing a [component definition](https://github.com/contentful/experience-builder/wiki/Component-Definition-schema)
* registering a component with the help of `defineComponents` function

Our sdk enables you to handle component registrations in 2 possible ways:
* outside of the react lifecycle
* within the react lifecycle (from useEffect)

Below you can see examples of both:

### Registration outside of the react lifecycle (recommended)

We believe that it would be safer and more reliable to register all components from the very beginning, so this example is our recommended way of component registration.

In order to apply it, import the `defineComponents` directly from our side sdk

```ts
import { defineComponents } from '@contentful/experiences-sdk-react';

import { Component1, Component2 } from '/components';
import { component1Definition, component2Definition } from '/componentDefinitions';
 
defineComponents([
  {
    component: Component1,
    definition: component1Definition
  },
  {
    component: Component2,
    definition: component2Definition
  }
]);
```

This approach should fit better in case you render your pages on the server side, or in case you wanted to create one file with all the component registrations that you import once.

> Note! At the moment of writing, the sdk doesn't support pre-fetching on the server, so server side generation is not supported yet

### Registration within the react lifecycle (deprecated)

You can also get `defineComponents` function returned from the `useExperienceBuilder` hook.

```tsx
import { useEffect } from 'react';
import { useExperienceBuilder } from '@contentful/experiences-sdk-react';

import { Component1, Component2 } from '/components';
import { component1Definition, component2Definition } from '/componentDefinitions';

const MyPage = () => {
   const { defineComponents } = useExperienceBuilder(config);
 
   useEffect(() => {
     defineComponents([
       {
         component: Component1,
         definition: component1Definition
       },
       {
         component: Component2,
         definition: component2Definition
       }
     ]);
   }, [defineComponents]);  
}
```

As you can see, the function is identical and is used the same way, however you have to register your components during a client run due to the `useEffect`.

It can become useful in case for some reason you prefer to not register some components from the start and instead register them later dynamically.

### Enabling tooltips for Registered Components
Notice how in the `ComponentDefinition` type that there's an optional tooltip field defined as 
```
  tooltip?: {
    imageUrl?: string;
    description: string;
  };
```

When defining a tooltip, only the description is required. However, you are also able to provide your editors with a visual description of the registered component along with the description. With these options, you are enabled to customize a powerful educational experience for your users.

----

Defining just the description will output a tooltip like

![Screenshot 2024-03-14 at 10 58 13 AM](https://github.com/contentful/experience-builder/assets/124832189/88379d23-ad8a-4fe5-a182-47c16042857d)

----

Providing an image url along with a description with output a tooltip like

![Screenshot 2024-03-14 at 10 53 41 AM](https://github.com/contentful/experience-builder/assets/124832189/56ce56e4-1af1-4ee7-8ac6-5a1c6c84e345)

----

## Component Wrapper

Components that are registered will be encapsulated within a `<div>` element, serving as a wrapping container for the component.

All the styles generated from Experiences will be applied to the wrapping container instead of the component itself. This will make it so the additional styles don't interfere with your component's styles.

### Disabling the wrapping container

The wrapping container can be disabled by setting the `wrapComponent` option to `false` in the component registration.

```ts
import { defineComponents } from '@contentful/experiences-sdk-react';

import { Component } from '/components';
import { componentDefinition } from '/componentDefinitions';
 
defineComponents([
  {
    component: Component,
    definition: componentDefinition,
    options: { wrapComponent: false }
  }
]);
```

### Changing the wrapping container tag

The wrapping container tag can be changed by setting the `wrapContainerTag` option in the component registration.

```ts
import { defineComponents } from '@contentful/experiences-sdk-react';

import { Component } from '/components';
import { componentDefinition } from '/componentDefinitions';
 
defineComponents([
  {
    component: Component,
    definition: componentDefinition,
    options: { wrapContainerTag: 'span' }
  }
]);
```

## Built-In Components

Contentful provides some built-in basic components such as Heading, Text, Rich Text, Image, and Button. These basic components are enabled by default. If desired, you can disable these components when defining your custom components using the `defineComponents` function.

### Disabling All Built-In Components

To disable all built-in components, pass an options object to `defineComponents` with `enabledBuiltInComponents` set to an empty array.

To use this option, update to `@contentful/experiences-sdk-react` version `0.0.1-alpha.2` or later.

```ts
defineComponents(
  [
    /* custom component definitions */
  ],
  {
    enabledBuiltInComponents: [],
  }
);
```

### Enabling Specific Built-In Components

You can also choose to enable only specific built-in components. To do this, pass an array of the IDs of the components you want to enable to `enabledBuiltInComponents`.

To use this option, update to `@contentful/experiences-sdk-react` version `0.0.1-alpha.2` or later.

In the following example, all built-in components except the Image component are enabled:

```ts
import { CONTENTFUL_COMPONENTS } from '@contentful/experiences-sdk-react';

defineComponents(
  [
    /* custom component definitions */
  ],
  {
    enabledBuiltInComponents: [
      CONTENTFUL_COMPONENTS.button.id,
      CONTENTFUL_COMPONENTS.heading.id,
      // CONTENTFUL_COMPONENTS.image.id, /* disabled */
      CONTENTFUL_COMPONENTS.richText.id,
      CONTENTFUL_COMPONENTS.text.id,
    ],
  }
);
```

Note: The Image component is disabled in this example because its ID (`CONTENTFUL_COMPONENTS.image.id`) is not included in the `enabledBuiltInComponents` array.