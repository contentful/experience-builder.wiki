## Component Definition

A component definition is a javascript object of the following required properties:

```ts
import type { ComponentDefinition } from '@contentful/experience-builder'

const componentDefinition: ComponentDefinition = {
   id: string;
   name: string;
   variables: {
      [variableName]: {
         type: 'Text' | 'RichText' | 'Number' | 'Date' | 'Boolean' | 'Location' | 'Object';  
      },
      ...
   }
}
```

Such object must describe the component with the properties it supports and be unique for each component type. This means, that each component definition has to have a unique `id`, as well as `variableName` defined, needs to exactly match the name of the property, supported by a related component.

Below you can find a table of all supported properties of a component definition object

## Component Definition Schema

Property  |  Required  | Value Type |  Default Value  |  Description
---|---|---|---|---
id  |  true  |  string  |  undefined  |  Unique arbitrary string. Will be used to identify the component that has to render at a certain place on a page|
name  |  true  |  string  |  undefined  |  <img src="https://github.com/contentful/experience-builder/assets/4171202/8476b90f-4877-484d-8aa1-79ed33919262" alt="Registered component card with name on it" align="right" /> User friendly name of the registered component, which will be rendered to the user within the experience builder
category  |  false  |  string  |  undefined  |  <img src="https://github.com/contentful/experience-builder/assets/4171202/1ed32367-7911-4091-b618-1507d34a5c98" alt="Grouped registered components" align="right" /> Arbitrary string. All component definitions which have the same `category` value will be grouped together within the experience builder. 
children  |  false  |  boolean  |  false  |  Indicates whether such component supports nesting. If `true` - such component can be used as a container and other components can be nested within as `children` elements
thumbnailUrl  |  false  |  boolean  |  undefined  |  <img src="https://github.com/contentful/experience-builder/assets/4171202/8476b90f-4877-484d-8aa1-79ed33919262" alt="Registered component card with thumbnail image on it" align="right" /> The image provided will be rendered within the registered component card in the experience builder
variables  |  true  |  object  |  undefined  |  Key-value pair, where key is the prop name (defined by component implementation) and value is [the variable definition](https://github.com/contentful/experience-builder/wiki/Component-Definition-schema#variable-definition)
builtInStyles  |  false  |  Array<string>  |  ['cfMargin']  |  For each value provided, experience builder UI will render a dedicated control, which for selecting a respective style value. Such style value will then be provided into the registered component as `className` prop. <br><br> Possible values: ['cfHorizontalAlignment', 'cfVerticalAlignment', 'cfMargin', 'cfPadding', 'cfBackgroundColor', 'cfWidth', 'cfMaxWidth', 'cfHeight', 'cfFlexDirection', 'cfFlexWrap', 'cfBorder', 'cfGap', 'cfBackgroundImageUrl', 'cfBackgroundImageScaling', 'cfBackgroundImageAlignment', 'cfFontSize', 'cfFontWeight', 'cfLineHeight', 'cfLetterSpacing', 'cfTextColor', 'cfTextAlign', 'cfTextTransform', 'cfTextBold', 'cfTextItalic', 'cfTextUnderline']. <br><br> Please [check below](https://github.com/contentful/experience-builder/wiki/Component-Definition-schema#using-built-in-styles) for an example

### Variable Definition

Property  |  Required  | Value Type |  Default Value  |  Description
---|---|---|---|---
type  |  true  |  string  |  undefined  |  Data type of the prop, expected by a component. Possible values: `Text`, `RichText`, `Number`, `Date`, `Boolean`, `Location`, `Object`
validations  |  false  |  object  |  undefined  |  At the moment only `in` validation is implemented, which allows to define pre-defined values, which will be displayed in experience builder `<select>` control
group  |  false  |  string  |  'content'  |  Possible values: `style`, `content`. Marks a prop as a design variable if `style` is provided. Design variables get hardcoded in the experience entry and do not allow binding (getting a value by a reference from an existing entry or asset). Read more about it [below in this document](https://github.com/contentful/experience-builder/wiki/Component-Definition-schema#variable-types-in-experience-builder)
description  |  false  |  string  |  undefined  | Description to the variable. Can be a place to give a user friendly explanation of the variable's purpose. A hint will be rendered as part of the control in experience builder UI
displayName  |  false  |  string  |  undefined  | User friendly name of the prop. Will be rendered in experience builder UI
defaultValue  |  false  |  any  |  undefined  | A value, which will be used by default if no value for a prop has been selected. The value type must match the expected value type by the component. Eg: `boolean` if component prop expects `boolean`

### Variable types in experience builder

Experience builder divides all variables into two types: `Design` and `Content`

#### Content variables

<img align="left" src="https://github.com/contentful/experience-builder/assets/4171202/a6e7c9ea-f1ec-44a8-9209-3adf74303a38" alt="Content ab in experience builder with expanded control to show binding" />

Content variables are variables that provide data for your components. Such data is part of your Data Domain and you are probably already storing it in Entries or Assets.

Values for such variables can be provided as one-offs, typing them manually, or could be instead taken by reference from existing Entries or Assets. We call such operation - `Binding`.

To make a variable a `Content` variable, set `group` to `content` in its variable definition.

Such variables are rendered in a specific tab - Content tab.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

#### Design variables

<img align="left" src="https://github.com/contentful/experience-builder/assets/4171202/d5c041eb-af4c-42db-ad67-e45073d41de3" alt="Design tab of experience builder" />

Design variables are variables that allow to change visual representation of a component. We believe, that such values are not part of the Data Domain and hence should not be stored in Entries or Assets and can be set by the user for each component on the go.

To make a variable a `Design` variable, set `group` to `style` in its variable definition

Such variables are rendered in a specific tab - Design tab.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

### Using built in styles
You can enable the built in style widgets that are out of the box supported in sections and containers for your imported components. 

```ts
import type { ComponentDefinition } from '@contentful/experience-builder';

export const subheadingComponentDefinition: ComponentDefinition = {
  id: 'subheading',
  name: 'Subheading',
  builtInStyles: ['cfMargin', 'cfPadding', 'cfBackgroundColor'],
  variables: {
     // other configuration
  }
};
```

By including the builtInStyles  attribute in the definition like above we have enabled the following built in styles:
* Margin
* Padding
* Background

These options will now appear in the Design tab when we select a Subheading component. Once we select the desired styles these will be applied to the component as shown below:

<img src="https://github.com/contentful/experience-builder/assets/4171202/5083cbfd-7bd5-4f68-ae5a-bf5edd26b41a" width="50%" alt="Design tab with inherited default controls for margin padding and background styles" />

**Important to note:**
* `Margin` widget is by default enabled for all components. You can set `builtInStyles` to `[]` in order to disable it.
* The component needs to accept `className` property for this feature to work. In other cases changes in the Design tab will have no effect on the component.

### Modifying the default value for built in styles
Default values can be specified when using built in styles in the component definition.

To use a built in style with a custom default value:
1. Remove the built in style's prop name from the `builtInStyles` array (otherwise the custom default value is ignored)
2. Add the built in style to the `variables` object as a key-value pair, where key is the style prop name and value is the full [variable definition](#variable-definition) which includes your new `defaultValue`

The following example demonstrates a component definition that uses the built in styles for margin and padding. The margin widget will be enabled with the standard default value, while the padding widget is enabled with a custom default value of `'0 10px 0 10px'`:
```ts
import type { ComponentDefinition } from '@contentful/experience-builder';

const exampleComponentDefinition: ComponentDefinition = {
   id: 'example',
   name: 'Example',

   // Enable the margin widget with its standard default value
   builtInStyles: ['cfMargin'],

   // Enable the padding widget with a custom default value
   variables: {
      cfPadding: {
         displayName: 'Padding',
         type: 'Text',
         group: 'style',
         defaultValue: '0 10px 0 10px'
      }
   }
};
```
