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