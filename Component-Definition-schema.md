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
name  |  true  |  string  |  undefined  |  User friendly name of the registered component, which will be rendered to the user within the experience builder |
category  |  false  |  string  |  undefined  |  Arbitrary string. All component definitions which have the same `category` value will be grouped together within the experience builder
children  |  false  |  boolean  |  false  |  Indicates whether such component supports nesting. If `true` - such component can be used as a container and other components can be nested within as `children` elements
thumbnailUrl  |  false  |  boolean  |  undefined  |  The image provided will be rendered within the registered component card in the experience builder
variables  |  true  |  object  |  undefined  |  Key-value pair, where key is the prop name and value is the prop definition
builtInStyles  |  false  |  Array<string>  |  [`cfMargin`]  |  For each value provided, experience builder UI will render a dedicated control, which enables users to select a style value. Such style value will then be provided into the registered component as `className` prop. Possible values: [`cfHorizontalAlignment`, `cfVerticalAlignment`, `cfMargin`, `cfPadding`, `cfBackgroundColor`, `cfWidth`, `cfMaxWidth`, `cfHeight`, `cfFlexDirection`, `cfFlexWrap`, `cfBorder`, `cfGap`, `cfBackgroundImageUrl`, `cfBackgroundImageScaling`, `cfBackgroundImageAlignment`]

### Prop Definition
Property  |  Required  | Value Type |  Default Value  |  Description
---|---|---|---|---
type  |  true  |  string  |  undefined  |  Data type of the prop, expected by a component. Possible values: `Text`, `RichText`, `Number`, `Date`, `Boolean`, `Location`, `Object`
validations  |  false  |  object  |  undefined  |  At the moment only `in` validation is implemented, which allows to define pre-defined values, which will be displayed in experience builder `<select>` control
group  |  false  |  string  |  'content'  |  Possible values: `group`, `content`. Marks a prop as a visual setting if `group` is provided. Values for visual settings get hardcoded in the experience entry and do not allow binding (getting a value by a reference from an existing entry or asset)
description  |  false  |  string  |  undefined  | Description to the variable. Can be a place to give a user friendly explanation of the variable's purpose. A hint will be rendered as part of the control in experience builder UI
displayName  |  false  |  string  |  undefined  | User friendly name of the prop. Will be rendered in expereince builder UI
defaultValue  |  false  |  any  |  undefined  | A value, which will be used by default if no value for a prop has been selected. The value type must match the expected value type by the component. Eg: `boolean` if component prop expects `boolean`