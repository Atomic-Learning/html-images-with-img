In an HTML file, the `<img>`{.html} tag is used to insert images. The element is a void element, meaning it does not have a closing tag.

# The `src`{.html} Attribute

The `<img>`{.html} tag requires the `src`{.html} attribute, which specifies the URL of the image to be displayed. The value of the `src`{.html} attribute can be a relative or absolute URL. Different tools used to make and store websites will have different ways that image files can be stored and served, and this will affect the exact syntax required in the path provided to `src`{.html}.

# The `alt`{.html} Attribute

The `alt`{.html} attribute is not required by the parser, but it should almost always be included when you use the `<img>`{.html} tag. The `alt`{.html} attribute provides alternative text for the image if it cannot be displayed. This is important for accessibility, as it allows screen readers to describe the image to users who are visually impaired. If an image is purely decorative, use an empty value (`alt=""`{.html}) so assistive technologies can ignore it. Alternative text should describe the image's purpose in context, rather than generic text such as "image".

# Examples

The following code demonstrates how to use the `<img>`{.html} tag:

```html
<img src="resources/image.png" alt="Description of the image">
```

This will render as:

![Description of the image](resources/image.png)

If an image cannot be found at the specified `src`{.html} URL, the browser will display the alternative text provided in the `alt`{.html} attribute instead, which will look something like this:

![An error showing a generic logo and the alt text of an image.](resources/unknown_image_error_display.png)
