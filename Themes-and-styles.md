Themes and styles allow you to customize the look and feel of your application without the need to alter the library code.

### Themes

Themes contain all the colors of all the views of the app. They are reprensented by the `Theme` class. The default theme `Theme::horizon()` has color schemes that matches HOS as closely as possible.

Each theme contains the colors of two variants: the light one and the dark one. The active variant is selected automatically on HOS, and defaults to light on PC. You can use the dark theme on PC by running your code with the `BOREALIS_THEME` environment variable set to `DARK`.

To customize the theme of your app, create a custom class that inherits `Theme`. Then, in the class constructor, change the values in the `colors` array. Finally, give an instance of your new class when calling `Application::init()`.

Views support overriding their theme variant by calling `overrideThemeVariant`. This way you can, for example, create a dark button in a light app. To be used with `Application::getThemeValuesForVariant()`.

### Styles

Styles contain all the metrics of all the views of the app. They are represented by the `Style` class. Here as well, the default style `Style::horizon()` is made to match HOS as closely as possible.

You can change the style of your app the same way as changing the theme - create a custom `Style` class and give it to `Application::init()`.