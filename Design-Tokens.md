## Design Tokens

Design tokens allow you to easily manage and use consistent design values throughout Experiences.

To use design tokens, update to `@contentful/experiences-sdk-react` version `0.0.1-alpha.2` or later.

To register design tokens, import the `defineDesignTokens` function and provide your design tokens definition.

Below you can see an example of design tokens definition:

```ts
import { defineDesignTokens } from '@contentful/experiences-sdk-react';

// register design tokens
defineDesignTokens({
  spacing: { XS: '4px', S: '16px', M: '32px', L: '64px', XL: '128px' },
  sizing: { XS: '16px', S: '100px', M: '300px', L: '600px', XL: '1024px' },
  color: { Slate: '#94a3b8', Azure: 'azure', Orange: '#fdba74', Blue: '#0000ff' },
  border: {
    Azure: { width: '1px', style: 'solid', color: 'azure' },
    Hero: { width: '2px', style: 'dashed', color: '#ffaabb' },
    Card: { width: '1px', style: 'solid', color: '#ffccbb' },
    Carousel: { width: '2px', style: 'dotted', color: 'rgba(30, 25, 25, 0.75)' },
  },
  fontSize: { XS: '12px', SM: '14px', MD: '16px', LG: '24px', XL: '32px' },
  lineHeight: { XS: '1', SM: '1.25', MD: '1.5', LG: '200%' },
  letterSpacing: { None: '0', XS: '0.05em', SM: '0.1em', MD: '0.15em', LG: '0.2em' },
  textColor: { Dark: '#1a1a1a', Light: '#efefef', Slate: '#94a3b8' },
});
```

## Design Tokens Definition schema

In the Experiences' design sidebar, specific design tokens such as `spacing`, `sizing`, `color`, `border`, `fontSize`, `lineHeight`, `letterSpacing`, and `textColor` are used by input elements. These design tokens directly influence the design attributes within the sidebar. Additionally, you have the flexibility to define your own custom key-value pairings.

Among these, the `border` design tokens are unique. They are defined as an object with three distinct parts, in contrast to other design tokens which are typically defined as straightforward key-value objects.

----

### Design Token: `spacing`

Affects the **Layout** section of the Design sidebar for both Margin and Direction sections.

**Type Definition:**
```ts
spacing: { [key: string]: string }
```

**Properties:**
- `key`: Name of the design token.
- `value`: Any valid css value for margin and padding (px, %, em, and rem are supported).

<img width="260" alt="Screenshot 2024-03-06 at 10 05 21 AM" src="https://github.com/contentful/experience-builder/assets/124832189/2a8385a9-25cc-45c8-8b63-6ab91b1b32e3">

----

### Design Token: `sizing`
Affects the **Size** section of the Design sidebar for both Height and Width when the fixed option is selected.

**Type Definition:**
```ts
[key: string]: string
```

**Properties:**
- `key`: Name of the design token.
- `value`: Any valid css value for height and width (px, %, em, and rem are supported).

<img width="259" alt="Screenshot 2024-03-06 at 10 05 50 AM" src="https://github.com/contentful/experience-builder/assets/124832189/ae585120-b2d7-4572-818c-46d19f767e40">

----

### Design Token: `color`
Affects the **Background** section of the Design sidebar.

**Type Definition:**
```ts
[key: string]: string
```

**Properties:**
- `key`: Name of the design token.
- `value`: Any valid color value like hexcode, RGBA, RGB, and named colors. Note that css variables are not officially supported for this field.

<img width="256" alt="Screenshot 2024-03-06 at 10 06 08 AM" src="https://github.com/contentful/experience-builder/assets/124832189/b7d1e87e-5d7c-45f7-b8d9-e60461a11485">

----

### Design Token: `border`
Affects the **Border** section of the Design sidebar.

**Type Definition:**
```ts
[key: string]: {
    width: string
    style: 'solid' | 'dashed' | 'dotted'
    color: string
}
```

**Properties:**
- `key`: Name of the design token.
- `value.width`: Any valid css value for margin and padding (px, %, em, and rem are supported).
- `value.style`: Must be one of 'solid', 'dashed', or 'dotted'.
- `value.color`: Any valid color value like hexcode, RGBA, RGB, and named colors. Note that css variables are not officially supported for this field.

<img width="257" alt="Screenshot 2024-03-06 at 10 09 38 AM" src="https://github.com/contentful/experience-builder/assets/124832189/e6d5dfc1-3dd2-4cd9-9317-bc0c1e404da9">

----

### Design Token: `fontSize`
Affects the **Font Size** input control in the Text section of the Design sidebar.

**Type Definition:**
```ts
[key: string]: string
```

**Properties:**
- `key`: Name of the design token.
- `value`: Any valid css value for font-size (px, pt, %, em, and rem are supported).

![font-sizescreenshot](https://github.com/contentful/experience-builder/assets/8539634/63939fef-7042-4c1b-a5d8-9eeb91a226fa)

----

### Design Token: `lineHeight`
Affects the **Line Height** input control in the Text section of the Design sidebar.

**Type Definition:**
```ts
[key: string]: string
```

**Properties:**
- `key`: Name of the design token.
- `value`: Any valid css value for line-height (number, px, %, em, and rem are supported).

![line-height-screenshot](https://github.com/contentful/experience-builder/assets/8539634/45765312-9948-4aea-8120-baaff586515c)

----

### Design Token: `letterSpacing`
Affects the **Letter Spacing** input control in the Text section of the Design sidebar.

**Type Definition:**
```ts
[key: string]: string
```

**Properties:**
- `key`: Name of the design token.
- `value`: Any valid css value for letter-spacing (number, px, %, em, and rem are supported).

![letter-spacing-screenshot](https://github.com/contentful/experience-builder/assets/8539634/cfadf659-46cd-46b8-b640-be0984be7fae)

----

### Design Token: `textColor`
Affects the **Text Color** input control in the Text section of the Design sidebar.

**Type Definition:**
```ts
[key: string]: string
```

**Properties:**
- `key`: Name of the design token.
- `value`: Any valid color value like hexcode, RGBA, RGB, and named colors. Note that css variables are not officially supported for this field.

![text-color-screenshot](https://github.com/contentful/experience-builder/assets/8539634/73b6c954-6428-4ab3-a625-b6e2e5816170)

----
