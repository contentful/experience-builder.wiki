Our sdk enables you to handle component registrations in 2 possible ways:
* outside of the react lifecycle
* within the react lifecycle (from useEffect)

Below you can see examples of both:

## Registration outside of the react lifecycle (recommended)

In order to use it, import the `defineComponents` directly from our side sdk

```ts
import { defineComponents } from '@contentful/experience-builder'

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
])
```

This approach should fit better in case you render your pages on the server side, or in case you wanted to create one file with all the component registrations that you import once.

> Note! At the moment of writing, the sdk doesn't render the page on the server, so server side rendering is not supported yet

## Registration within the react lifecycle

You can also get `defineComponents` function returned from the `useExperienceBuilder` hook.

```tsx
import { useEffect } from 'react'
import { useExperienceBuilder } from '@contentful/experience-builder'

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

## Recommended approach

We believe that it would be safer and more reliable to register all components from the very beginning, so the first example would be our recommended way of component registration


