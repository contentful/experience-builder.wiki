## @contentful/experiences-sdk-react alpha.12

BREAKING CHANGE:

In alpha.12, the basic component ids have all been renamed to be prefixed with 'contentful-'. This means that any existing experiences that use basic components won't work until the old components are updated with the new.

Any existing experiences using the basic components will need to be updated. To do so, import and run the `maintainBasicComponentIdsWithoutPrefix` method and run it early on in your application (before the first `ExperienceRoot` is rendered) like so:

```tsx
import { maintainBasicComponentIdsWithoutPrefix } from '@contentful/experiences-sdk-react';
maintainBasicComponentIdsWithoutPrefix();
```

This will register a set of the basic components with the older ids and allow your experiences to continue to work. To migrate to the new components, replace any of the components marked with "[OLD]" in the editor with their newer counterparts (without the '[OLD]').

The `maintainBasicComponentIdsWithoutPrefix` is meant to help older experiences built on a early alpha release to migrate and will be removed in the next major release.


## Package rename to latest official alpha version
How to upgrade to Experiences "@contentful/experiences-sdk-react": "0.0.1-alpha.x",

### Deprecations to new equivalent renames
* `@contentful/experience-builder` to `@contentful/experiences-sdk-react`
* `@contentful/experience-builder-core` to `@contentful/experiences-core`
* `@contentful/experience-builder-components` to `@contentful/experiences-components-react`
* `@contentful/experience-builder-visual-editor` to `@contentful/experiences-visual-editor-react`
* `@contentful/experience-builder-storybook-addon` to `@contentful/experiences-storybook-addon`

Npm packages of the new packages can be found here: https://www.npmjs.com/search?q=%40contentful%2Fexperiences

### Migration
Reference: https://www.npmjs.com/package/@contentful/experiences-sdk-react
1. Run `npm i @contentful/experiences-sdk-react` and ensure that your `package.json` contains ```"@contentful/experiences-sdk-react": "0.0.1-alpha.x"```
2. Make sure to delete any references to `@contentful/experience-builder` in your `package.json` and then run `npm i`
3. Ensure that all imports in your code are changed so that it references `@contentful/experiences-sdk-react`

NOTE: If you are starting a fresh project, only the npm install step described in step 1 is needed.

##
##


## v2.6.0+

Starting from version `2.6.0` of our sdk, we expect the experience to be fetched outside of `<ExperienceRoot />`.

### Deprecations
* `useExperienceBuilder`
* `slug` prop of `<ExperienceRoot />` is optional and marked as deprecated

### Migration

Before `2.6.0`

```tsx
import { useExperienceBuilder, ExperienceRoot } from '@contentful/experience-builder'
import { createClient } from 'contentful';

const client = createClient({...});

const App = () => {
  const { experience, defineComponents } = useExperienceBuilder({
     client,
     mode: 'preview',
     experienceTypeId: 'article'
  })

  const locale = router.locale;
  const slug = router.slug;

  useEffect(() => {
    defineComponents([ { component: MyButton, definition: {...} }])
  }, []);

  return (
     <ExperienceRoot experience={experience} slug={slug} locale={locale} />
  );
}
```

After `2.6.0`

If we would describe the main change in one sentence - starting from 2.6.0 we expect all the data to be fetched outside of `<ExperienceRoot />`

```tsx
import { useFetchExperience, ExperienceRoot, defineComponents } from '@contentful/experience-builder'
import { createClient } from 'contentful';

const client = createClient({...});

defineComponents([
  { component: MyButton, definition: {...} }
]);

const App = () => {
  const hasFetched = useRef(false);

  const { experience, fetchBySlug } = useFetchExperience({
     client,
     mode: 'preview',
  })

  const locale = router.locale;
  const slug = router.slug;

  useEffect(() => {
    if (!hasFetched.current) {
       try {
          fetchBySlug({ slug, locale, experienceTypeId: 'article' });
       } catch (e) {
         // handle error
       }
    }
  }, [locale, slug]);


  if (!experience) {
    return null;
  }

  return (
     <ExperienceRoot experience={experience} locale={locale} />
  );
}
```