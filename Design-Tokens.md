## Design Tokens

Design tokens allow you to easily manage and use consistent design values throughout experience builder.

In order to define and register design tokens, you can import the `defineDesignTokens` function and provide your design tokens definition.

Below you can see an example of a design tokens definition:

```ts
import { defineDesignTokens } from '@contentful/experience-builder';

// register design tokens
defineDesignTokens({
  spacing: { XS: '4px', S: '16px', M: '32px', L: '64px', XL: '128px' },
  sizing: { XS: '16px', S: '100px', M: '300px', L: '600px', XL: '1024px' },
  color: { Slate: '#94a3b8', Azure: 'azure', Orange: '#fdba74', Blue: '#0000ff' },
  border: {
    Azure: { width: '1px', style: 'outside', color: 'azure' },
    Hero: { width: '2px', style: 'outside', color: '#ffaabb' },
    Card: { width: '1px', style: 'inside', color: '#ffccbb' },
    Carousel: { width: '2px', style: 'outside', color: 'rgba(30, 25, 25, 0.75)' },
  },
  fontSize: { XS: '12px', SM: '14px', MD: '16px', LG: '24px', XL: '32px' },
  lineHeight: { XS: '1', SM: '1.25', MD: '1.5', LG: '200%' },
  letterSpacing: { None: '0', XS: '0.05em', SM: '0.1em', MD: '0.15em', LG: '0.2em' },
  textColor: { Dark: '#1a1a1a', Light: '#efefef', Slate: '#94a3b8' },
});
```

The design sidebar in experience builder has key terms such as `spacing`, `sizing`, `color`, `border`, `fontSize`, `lineHeight`, `letterSpacing`, and `textColor`. These terms are reserved to affect the design sidebar. You can also define your own custom key-value pairings.

The `border` design tokens are defined as an object with three parts, unlike other design tokens which are defined as simple key-value objects.

## Design Tokens Definition

### **spacing**
Affects the **Layout** section of the Design sidebar for both Margin and Direction sections.

```ts
[key: string]: string
```
- `key`: Any valid string.
- `value`: Any valid css value for margin and padding (px, %, em, and rem is supported).

![spacing-screenshot](https://github.com/contentful/experience-builder/assets/124832189/f31b2ad6-9e76-4722-91da-2f1718b9a3a4)
------------------------------------------------------------------

### **sizing**
Affects the **Size** section of the Design sidebar for both Height and Width when the fixed option is selected.

```ts
[key: string]: string
```
- `key`: Any valid string.
- `value`: Any valid css value for height and width (px, %, em, and rem is supported).

![sizing-screenshot](https://github.com/contentful/experience-builder/assets/124832189/657e0de9-197b-4adc-a00e-6d6609976c11)
------------------------------------------------------------------

### **background**
Affects the **Background** section of the Design sidebar.

```ts
[key: string]: string
```
- `key`: Any valid string.
- `value`: Any valid color value like hexcode, RGBA, RGB, and named colors. Note that css variables are not officially supported for this field.

![background-screenshot](https://github.com/contentful/experience-builder/assets/124832189/ad6cb931-3f18-4aee-8611-c673438a5557)
------------------------------------------------------------------

### **border**
Affects the **Border** section of the Design sidebar.

```ts
[key: string]: {
    width: string
    style: 'inside' | 'outside'
    color: string
}
```
- `key`: Any valid string.
- `value.width`: Any valid css value for margin and padding (px, %, em, and rem is supported).
- `value.style`: Must be one of 'outside' or 'inside'.
- `value.color`: Any valid color value like hexcode, RGBA, RGB, and named colors. Note that css variables are not officially supported for this field.

![border-screenshot](https://github.com/contentful/experience-builder/assets/124832189/74148d13-8d34-4be0-9eaf-4c0b1310e3e9)
------------------------------------------------------------------

### **fontSize**
Affects the **Font Size** input control in the Text section of the Design sidebar.

Note: The Font Size input control only displays when selecting a component that has enabled the 'cfFontSize' builtInStyle option in its component definition.

```ts
[key: string]: string
```
- `key`: Any valid string.
- `value`: Any valid css value for font-size (px, pt, %, em, and rem is supported).

![font-sizescreenshot](https://github.com/contentful/experience-builder/assets/8539634/63939fef-7042-4c1b-a5d8-9eeb91a226fa)
------------------------------------------------------------------

### **lineHeight**
Affects the **Line Height** input control in the Text section of the Design sidebar.

Note: The Line Height input control only displays when selecting a component that has enabled the 'cfLineHeight' builtInStyle option in its component definition.

```ts
[key: string]: string
```
- `key`: Any valid string.
- `value`: Any valid css value for line-height (number, px, %, em, and rem is supported).

![line-height-screenshot](https://github.com/contentful/experience-builder/assets/8539634/45765312-9948-4aea-8120-baaff586515c)
------------------------------------------------------------------

### **letterSpacing**
Affects the **Letter Spacing** input control in the Text section of the Design sidebar.

Note: The Letter Spacing input control only displays when selecting a component that has enabled the 'cfLetterSpacing' builtInStyle option in its component definition.

```ts
[key: string]: string
```
- `key`: Any valid string.
- `value`: Any valid css value for letter-spacing (number, px, %, em, and rem is supported).

![letter-spacing-screenshot](https://github.com/contentful/experience-builder/assets/8539634/cfadf659-46cd-46b8-b640-be0984be7fae)
------------------------------------------------------------------

### **textColor**
Affects the **Text Color** input control in the Text section of the Design sidebar.

Note: The Text Color picker control only displays when selecting a component that has enabled the 'cfTextColor' builtInStyle option in its component definition.

```ts
[key: string]: string
```
- `key`: Any valid string.
- `value`: Any valid color value like hexcode, RGBA, RGB, and named colors. Note that css variables are not officially supported for this field.

![text-color-screenshot](https://github.com/contentful/experience-builder/assets/8539634/73b6c954-6428-4ab3-a625-b6e2e5816170)
------------------------------------------------------------------
