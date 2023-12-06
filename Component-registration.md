## Component Requirements

In order to fully support experience builder, your registered components must match the following requirements:
* Handle `className` property, to enable experience builder to apply styles to the instance of a registered component
* Handle `onMouseDown`, `onClick` props. Experience builder prevents native click events (to avoid unnecessary redirects)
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
import { defineComponents } from '@contentful/experience-builder';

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
import { useExperienceBuilder } from '@contentful/experience-builder';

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

## Component Wrapper

Components that are registered will be encapsulated within a `<div>` element, serving as a wrapping container for the component.

All the styles generated from Experience Builder will be applied to the wrapping container instead of the component itself. This will make it so the additional styles don't interfere with your component's styles.

### Disabling the wrapping container

The wrapping container can be disabled by setting the `wrapComponent` option to `false` in the component registration.

```ts
import { defineComponents } from '@contentful/experience-builder';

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
import { defineComponents } from '@contentful/experience-builder';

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
