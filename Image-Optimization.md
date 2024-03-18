## Image Optimization

Image optimization in Studio Experiences can be effectively managed using Contentful's built-in asset manager. This can be achieved in two ways:

1. Using Contentful's built-in components, such as the Image and Structure components, which come with image optimization settings pre-configured.

2. For custom components, you can enable image optimization by including the relevant built-in styles in your component definition. This allows you to optimize your images using design settings provided in the Design sidebar.

Please note that the image optimization settings are currently designed to work exclusively with Contentful's built-in asset manager and will not function with externally hosted assets.

## Enabling Image Optimization for an Image Component

To enable image optimization for an image component, include `cfImageAsset` and `cfImageOptions` in the `builtInStyles` array of your component definition.

Here are the default variable definitions for these options:

```ts
cfImageAsset: {
  displayName: 'Image',
  type: 'Media',
  description: 'Image to display',
},
cfImageOptions: {
  displayName: 'Image options',
  type: 'Object',
  group: 'style',
  defaultValue: {
    width: '500px',
    height: '100%',
    objectFit: 'none',
    objectPosition: 'center center',
    quality: '100',
    targetSize: '500px',
  },
},
```

The `cfImageAsset` variable is used to select the image to display, while `cfImageOptions` allows you to customize the design settings for the image, such as width, height, object fit, object position, quality, and target size.

### Using the built-in Image component

The following steps provide an example of how to use the built-in Image component for image optimization:

1. Add the Image component to the canvas.

2. With the Image component selected, switch to the Content tab in the Right sidebar.

3. Click on the Image option in the menu to open the Content Source selection.

![image-component-binding](https://github.com/contentful/experience-builder/assets/8539634/6f684d01-247c-4dc6-88c8-e0bb7742f965)

4. Select an Asset for your image. Once the image asset has been selected, the image will render in the canvas.

![image-component-content-source](https://github.com/contentful/experience-builder/assets/8539634/011e1af3-df9d-401d-8c9b-00fc1ed23115)

5. With the image now rendered, the Design sidebar on the right will include Image Optimization and Image Fit settings.

![image-component-optimization](https://github.com/contentful/experience-builder/assets/8539634/cbe7747e-8e14-494e-b502-a2b6c03345b3)

By following these steps, you can effectively manage image optimization using Contentful's built-in asset manager.

## Enabling Image Optimization for a Background Image

To enable image optimization for a background image, include `cfBackgroundImageUrl` and `cfBackgroundImageOptions` in the `builtInStyles` array of your component definition.

Here are the default variable definitions for these options:

```ts
cfBackgroundImageUrl: {
  displayName: 'Background image',
  type: 'Media',
  description: 'Background image for component',
},
cfBackgroundImageOptions: {
  displayName: 'Background image options',
  type: 'Object',
  group: 'style',
  defaultValue: {
    scaling: 'fill',
    alignment: 'left top',
    quality: '100',
    targetSize: '2000px',
  },
},
```

The `cfBackgroundImageUrl` variable is used to select the background image for the component, while `cfBackgroundImageOptions` allows you to customize the design settings for the background image, such as scaling, alignment, quality, and target size.

### Adding background image to built-in structure components

The following steps provide an example of how to add a background image to built-in structure components:

1. Add a Structure component to the canvas. 

2. With the Structure component selected, switch to the Content tab in the Right sidebar.

3. Click on the Background Image option in the menu to open the Content Source selection.

![structure-component-binding](https://github.com/contentful/experience-builder/assets/8539634/4993a663-61bd-450a-8900-2bae9e51a97d)

4. Select an Asset for your background image. Once the image asset has been selected, the background image will render in the canvas.

![background-image-content-source](https://github.com/contentful/experience-builder/assets/8539634/9baca439-f8ca-4fa8-8334-123a6d4f9f72)

5. With the background image now rendered, the Design sidebar on the right will include Background Image and Image Optimization settings.

![structure-component-optimization](https://github.com/contentful/experience-builder/assets/8539634/3f32bdc6-9a75-47f5-bd22-808f8c0e6fdc)

By following these steps, you can effectively manage background image optimization using Contentful's built-in asset manager.
