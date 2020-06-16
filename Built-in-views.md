borealis has a number of built-in views that you can use to build a fancy app with minimal code. Here are some of them, what they do and how they work.

### `AppletFrame`

The `AppletFrame` can be used as a root frame for most applications.

It mimicks the Switch Settings app with a title (and an optional icon) in a header, a footer with some text on the left and a hint view on the right, and finally a fullscreen content panel in the center.

### `BoxLayout`

This layout allows you to stack views linearly, either vertically or horizontally. It supports some metrics parameters such as spacing between views and margins around the whole layout.

### `Button`

A classic button, with multiple possible styles (plain, bordered...). It can display text and an icon if needed.

### `Header`

This is a small and simple title with an optional blue rectangle next to it. Can be used to separate sections in a page.

### `Hint`

This displays the actions available for the currently focused view. See the page about inputs and actions for more details on actions and hints.

### `Image`

Displays an image, either from a file or from memory. The view supports multiple scaling and cropping methods.

### `Label`

Allows to write text in multiple different styles and sizes. Labels can either be multiline, which enables line wrapping, or single line.

Some alignment methods are uninmplemented or only available for multiline or single line labels.

You can use custom fonts, color and size for individual labels.

### `