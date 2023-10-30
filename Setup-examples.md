Setup and configuration examples

## Example Component:

```tsx
// components/MyButton.tsx
import React from 'react';

export function MyButton({ buttonTitle, buttonUrl, ...props }) {
  // WARNING:
  //  - you must spread the props as last argument to enable canvas interactions and proper rendering on canvas
  //  - be sure to ensure that onClick handlers are above the {...props} spreading so that they are stubbed
  //    during EDITOR mode
  return (
    <button onClick={() => (window.location.href = buttonUrl)} {...props}>
      {buttonTitle}
    </button>
  )
}
```

## Client Side Rendering (via provided `useFetchExperience` hook)

The example below show the fastest way to fetch the experience and use it with our sdk.

In this scenario, we are going to use `useFetchExperience` hook, provided by our sdk.

```tsx
import React, { useEffect, useMemo, useRef } from 'react'
import {
  useFetchExperience,
  ExperienceRoot,
  defineComponents
} from '@contentful/experience-builder'
import { createClient } from 'contentful'
import { useRouter } from 'next/router'

// definition can be seen at the top of this file
import { MyButton } from './components/MyButton';

const client = createClient({
  space: process.env.CTFL_SPACE_ID,
  environment: process.env.CTFL_ENV_ID,
  host: process.env.CTFL_API_HOST, // Supported values: 'preview.contentful.com' or 'cdn.contentful.com',
  accessToken: process.env.CTFL_TOKEN, // needs to be preview token if host = 'preview.contentful.com' and delivery token if 'cdn.contentful.com'
});

// 1. Define components outside of React
defineComponents([
  {
    component: MyButton, // definition can be seen at the top of this file
    definition: {
      id: 'my-button',
      name: 'MyButton',
      variables: {
        buttonTitle: { type: 'Text', defaultValue: 'Click me' },
        buttonUrl: {
          type: 'Text',
          defaultValue: 'https://www.contentful.com/',
        },
      },
    },
  },
])

// Example of the experience type id
const experienceTypeId = 'article';

const Home = () => {
  const router = useRouter();
  const isFirstAttempt = useRef(false);

  const { slug, locale } = router.query;

  // 2. Initialize the hook with the logic of fetching
  const { fetchBySlug, fetchById, experience, isFetching } = useFetchExperience({
    client, // preview or delivery client
    /**
     * Supported values 'preview' or 'delivery'
     * 'preview' mode will fetch and render unpublished data from Contentful's preview api. Automatically supports canvas interactions if opened on canvas from Contentful's web app
     * 'delivery' mode will fetch and render published data from Contentful's delivery api
     *
     * you have the flexibility to define your own logic to determine the mode in which you want to run your website (for example: depending on the query parameter / hardcoded for a specific deployed instance of the website / env variable)
     */
    mode: 'preview'
  })

  // 3. Fetch the experience
  useEffect(() => {
     const asyncFetch = async () => {
        try {
           const experience = await fetchBySlug({ slug, experienceTypeId, locale });
           if (!experience) {
             // handle 404 case
           }
        } catch (e) {
          // handle the errors
        }
     };

     if (!experience && isFirstAttempt.current) {
        asyncFetch();
        isFirstAttempt.current = true;
     }
  }, [experience, slug, experienceTypeId, locale, fetchBySlug]);

  if (!experience) {
    return null;
  }

  return (
    <ExperienceRoot
      experience={experience}
      // The locale that will appear on the website first
      // You could nicely tie it to the useParam() from router or internal state or locale manager
      // this value - en-US here is provided as an example reference
      locale={router.locale}
    />
  );
}
```

## Client Side Rendering (manually OR using provided fetchers)

The following example does not use the provided hook and instead uses provided fetchers. You may find this approach more flexible, if let's say given `fetchBySlug` and `fetchById` functions, provided by `useFetchExperience` hook do not provide the necessary fetching flexibility, which is required by the logic of your web application.

Additionally, this example also shows that you can have full control over data fetching, not use any `fetchers` and maybe even use a different client - it is up to you to decide what works best.

> Warning! At the moment of writing, we only support CDA/CPA response format, hence any other data format (eg: GraphQL) may not be processed correctly. To ensure maximum reliability, we recommend to refrain from passing GraphQL response format as the input data.

```tsx
import React, { useEffect, useMemo, useState } from 'react'
import {
  fetchers,
  createExperience,
  ExperienceRoot,
  defineComponents
} from '@contentful/experience-builder'
import { createClient } from 'contentful'
import { useRouter } from 'next/router'

// definition can be seen at the top of this file
import { MyButton } from './components/MyButton';

const client = createClient({
  space: process.env.CTFL_SPACE_ID,
  environment: process.env.CTFL_ENV_ID,
  host: process.env.CTFL_API_HOST, // Supported values: 'preview.contentful.com' or 'cdn.contentful.com',
  accessToken: process.env.CTFL_TOKEN, // needs to be preview token if host = 'preview.contentful.com' and delivery token if 'cdn.contentful.com'
});

/**
  * Supported values 'preview' or 'delivery'
  * 'preview' mode will fetch and render unpublished data from Contentful's preview api. Automatically supports canvas interactions if opened on canvas from Contentful's web app
  * 'delivery' mode will fetch and render published data from Contentful's delivery api
  *
  * you have the flexibility to define your own logic to determine the mode in which you want to run your website (for example: depending on the query parameter / hardcoded for a specific deployed instance of the website / env variable)
*/
const mode = 'preview';

// 1. Define components outside of React
defineComponents([
  {
    component: MyButton, // definition can be seen at the top of this file
    definition: {
      id: 'my-button',
      name: 'MyButton',
      variables: {
        buttonTitle: { type: 'Text', defaultValue: 'Click me' },
        buttonUrl: {
          type: 'Text',
          defaultValue: 'https://www.contentful.com/',
        },
      },
    },
  },
])

// example experience type id
const experienceTypeId = 'article';

const Home = () => {
  const router = useRouter();
  const isFirstAttempt = useRef(false);
  const [experience, setExperience] = useState<Experience | undefined>()

  const { slug, locale } = router.query;

  // 2. Fetch the experience
  useEffect(() => {
     const asyncFetch = async () => {
        try {
           // you can use one of the functions provided by fetchers or use your own way of fetching the experience entry
           const experience = await fetchers.fetchExperienceEntry({ client, experienceTypeId, locale, identifier: { slug } });
           if (!experience) {
             // handle 404 case
           }

           // fetches entities used in the experience
           const { entries, assets } = await fetchers.fetchReferencedEntities({ experienceEntry, client, locale });
           
           const experience = createExperience({
             experienceEntry,
             referencedEntries: entries,
             referencedAssets: assets,
             mode,
             locale
           });

           setExperience(experience)
        } catch (e) {
          // handle the errors
        }
     };

     if (!experience && isFirstAttempt.current) {
        asyncFetch();
        isFirstAttempt.current = true;
     }
  }, [slug, experienceTypeId, mode, locale, client]);

  if (!experience) {
    return null;
  }


  return (
    <ExperienceRoot
      experience={experience}
      // The locale that will appear on the website first
      // You could nicely tie it to the useParam() from router or internal state or locale manager
      // this value - en-US here is provided as an example reference
      locale={router.locale}
    />
  );
}
```

## Server side rendering (Next.js)

The following example shows the setup for server side rendering approach, powered by Next.js

```tsx
import { createClient } from 'contentful'
import { createExperience, fetchers, ExperienceRoot, defineComponents } from '@contentful/experience-builder';
import { GetServerSidePropsContext, InferGetServerSidePropsType } from 'next';

const client = createClient({
  space: process.env.CTFL_SPACE_ID,
  environment: process.env.CTFL_ENV_ID,
  host: process.env.CTFL_API_HOST, // Supported values: 'preview.contentful.com' or 'cdn.contentful.com',
  accessToken: process.env.CTFL_TOKEN, // needs to be preview token if host = 'preview.contentful.com' and delivery token if 'cdn.contentful.com'
});

// registering components
defineComponents([
  {
    component: MyButton, // definition can be seen at the top of this file
    definition: {
      id: 'my-button',
      name: 'MyButton',
      variables: {
        buttonTitle: { type: 'Text', defaultValue: 'Click me' },
        buttonUrl: {
          type: 'Text',
          defaultValue: 'https://www.contentful.com/',
        },
      },
    },
  },
])

// example experience type id
const experienceTypeId = 'article';

export const getServerSideProps = async ({
  params,
  locale,
}: GetServerSidePropsContext) => {
  const currentLocale = (locale || params?.locale) as string;
  const slug = params?.slug as string; // slug in this example, but devs can choose their own way

  try {
     const experienceEntry = await fetchers.fetchExperienceEntry({
       client,
       experienceTypeId,
       locale: currentLocale,
       identifier: {
         slug,
       },
     });

     if (!experienceEntry) {
       // handle 404 case
     }

     const { entries, assets } = await fetchers.fetchReferencedEntities({
       client,
       experienceEntry,
       locale: currentLocale,
     });

     return {
       props: {
         experienceEntry,
         referencedAssets: assets,
         referencedEntries: entries,
         slug,
         locale: currentLocale,
       },
     };
  } catch (e) {
    // handle error
  }
};

function SlugPage({
  experienceEntry,
  referencedAssets,
  referencedEntries,
  slug,
  locale,
}: InferGetServerSidePropsType<typeof getServerSideProps>) {

  const experience = createExperience({
    experienceEntry,
    referencedAssets,
    referencedEntries,
    locale,
    mode: mode as ExternalSDKMode,
  });

  if (!slug || !experienceEntry) {
    return <p>404 Page not found</p>;
  }

  return (
    <main style={{ width: '100%' }}>
      <ExperienceRoot experience={experience} locale={locale} />
    </main>
  );
}

export default SlugPage;
```

## Server Side Generation (Next.js)

The following example shows the setup for server side rendering approach, powered by Next.js

```tsx
import { createClient } from 'contentful';
import {
   defineComponents,
   ExperienceRoot,
   fetchers,
   createExperience
} from '@contentful/experience-builder';

const client = createClient({
  space: process.env.CTFL_SPACE_ID,
  environment: process.env.CTFL_ENV_ID,
  host: process.env.CTFL_API_HOST, // Supported values: 'preview.contentful.com' or 'cdn.contentful.com',
  accessToken: process.env.CTFL_TOKEN, // needs to be preview token if host = 'preview.contentful.com' and delivery token if 'cdn.contentful.com'
});

defineComponents([
  {
    component: MyButton, // definition can be seen at the top of this file
    definition: {
      id: 'my-button',
      name: 'MyButton',
      variables: {
        buttonTitle: { type: 'Text', defaultValue: 'Click me' },
        buttonUrl: {
          type: 'Text',
          defaultValue: 'https://www.contentful.com/',
        },
      },
    },
  },
])

// example experience type id
const experienceTypeId = 'article';

export const getStaticProps = async ({
  params,
  locale,
}: GetServerSidePropsContext) => {
  const currentLocale = (locale || params?.locale) as string;
  const slug = params?.slug as string;
  try {
     const experienceEntry = await fetchers.fetchExperienceEntry({
       client,
       experienceTypeId,
       locale: currentLocale,
       identifier: {
         slug,
       },
     });

     if (!experienceEntry) {
       // handle 404 case
     }

     const { entries, assets } = await fetchers.fetchReferencedEntities({
       client,
       experienceEntry,
       locale: currentLocale,
     });

     return {
       props: {
         experienceEntry,
         referencedAssets: assets,
         referencedEntries: entries,
         slug,
         locale: currentLocale,
       },
     };
 } catch (e) {
    // handle error
 }
};

export const getStaticPaths = async () => {
  const experienceEntries = await client.getEntries({
    content_type: experienceTypeId,
  });

  const locales = await client.getLocales()

  const paths = [];

  for (const locale of locales.items) {
    for (const experienceEntry of experienceEntries.items) {
      paths.push({ params: {
        id: experienceEntry.sys.id,
        slug: experienceEntry.fields.slug,
        locale: locale.code,
      }})
    }
  }

  return { paths, fallback: false };
}

function SlugPage({
  experienceEntry,
  referencedAssets,
  referencedEntries,
  slug,
  locale,
}: InferGetServerSidePropsType<typeof getStaticProps>) {

  const experience = createExperience({
    experienceEntry,
    referencedAssets,
    referencedEntries,
    locale,
    mode: mode as ExternalSDKMode,
  });

  if (!slug || !experienceEntry) {
    return <p>404 Page not found</p>;
  }

  return (
    <main style={{ width: '100%' }}>
      <ExperienceRoot experience={experience} locale={locale} />
    </main>
  );
}
```

## Gatsby website

The following example shows the SSG support for rendering gatsby pages
```ts
// gatsby-node.js
const path = require('path');
const { fetchers } = require('@contentful/experience-builder');
import { createClient } from 'contentful'

const mode = process.env.GATSBY_IS_PREVIEW === 'true' ? 'preview' : 'delivery';

// Supported values: 'preview.contentful.com' or 'cdn.contentful.com'
const host = mode === 'preview' ? 'preview.contentful.com' : 'cdn.contentful.com';

const client = createClient({
  space: process.env.CTFL_SPACE_ID,
  environment: process.env.CTFL_ENV_ID,
  host, 
  // needs to be preview token if host = 'preview.contentful.com' and delivery token if 'cdn.contentful.com'
  accessToken: process.env.CTFL_TOKEN
});

exports.createPages = async ({ graphql, actions, reporter }) => {
   const { createPage } = actions;

   // assuming that your experience type id is "experience"
   const response = await graphql(`
      allContentfulExperience {
         nodes {
            contentful_id
            slug
            title
            node_locale
            sys {
               contentType {
                  sys {
                     id
                  }
               }
            }
         }
      }
   `);

   if (response.errors) {
      // handle errors
   }

   const { nodes } = response.data.allContentfulExperience;

   for (const node of nodes) {
      const { slug, title, node_locale: localeCode, contentful_id, sys } = node;
      
      // at the moment of writing, we only support CDA/CPA response format, hence we can not use the data we fetched via graphql
      const experienceEntry = await fetchers.fetchExperienceEntry({
         client,
         experienceTypeId: sys.contentType.sys.id
         locale: localeCode,
         identifier: {
           id: contentful_id
         }
      });

      const { entries, assets } = await fetchers.fetchReferencedEntities({
         client,
         experienceEntry,
         locale: localeCode
      });

      createPage({
         path: `/experience/${slug}`,
         component: path.resolve('src/templates/experiencePage.js'),
         context: {
            title,
            expMode: mode,
            experienceEntry,
            referencedEntries: entries,
            referencedAssets: assets,
            locale: localeCode
         }
      });
   }
};
```

```tsx
// src/templates/experiencePage.js
import React from 'react'
import {
  createExperience,
  ExperienceRoot,
  defineComponents
} from '@contentful/experience-builder'

// definition can be seen at the top of this file
import { MyButton } from './components/MyButton';

// 1. Define components outside of React
defineComponents([
  {
    component: MyButton, // definition can be seen at the top of this file
    definition: {
      id: 'my-button',
      name: 'MyButton',
      variables: {
        buttonTitle: { type: 'Text', defaultValue: 'Click me' },
        buttonUrl: {
          type: 'Text',
          defaultValue: 'https://www.contentful.com/',
        },
      },
    },
  },
])

const ExperiencePage = ({ pageContext }) => {
  // 2. Create experience from page context data
  const { settings, experience, defineComponents } = createExperience({
    experienceEntry: pageContext.experienceEntry,
    referencedEntries: pageContext.referencedEntries,
    referencedAssets: pageContext.referencedAssets,
    locale: pageContext.locale,
    /**
     * Supported values 'preview' or 'delivery'
     * 'preview' mode will fetch and render unpublished data from Contentful's preview api. Automatically supports canvas interactions if opened on canvas from Contentful's web app
     * 'delivery' mode will fetch and render published data from Contentful's delivery api
     *
     * you have the flexibility to define your own logic to determine the mode in which you want to run your website (for example: depending on the query parameter / hardcoded for a specific deployed instance of the website / env variable)
     */
    mode: pageContext.expMode
  })

  // 3. Render your experience
  return (
    <ExperienceRoot
      experience={experience}
      // The locale that will appear on the website first
      locale={pageContext.locale}
    />
  );
}
```
