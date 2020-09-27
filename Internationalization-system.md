The library comes with a internationalization / localisation / translation system (call it whatever you want, I will use "i18n" in this page). It allows you to define all the strings of your app in separate files, outside of the code, and swap the set of strings used depending on the system _locale_ (language + country).

So far, only the Switch platform is able to detect current locale; PC platform is hardcoded to always use the default one.

**Hold up!** To learn, the best way is to look at the example, which showcases every feature of the system. This way you will see how to use multiple JSON files, nested strings and format strings. So I recommend to read the documentation to understand how the system works, and to look at the example to understand how to use it.

_The default locale is `en-US`._

## How does it work ?

You start by defining a set of _strings_, in one or more files. A string is a (localized) piece of text, identified by its _name_. Every locale has the same strings - the name and hierarchy are the same, but the values of the strings are obviously different (because it's localized).

Don't worry, we'll see later how to add strings to your app.

In the code, you use strings by their names. The system takes care of finding the corresponding text depending on the system current locale.

The lookup order of strings is the following:
1. current system language
2. default locale
3. string name as a fallback

### Example

Let's consider that you have the string `main/hello_world` on the two locales English and French:
1. on an English Switch, the lookup will return "Hello world"
2. on a French Switch, the lookup will return "Bonjour 🥖"
3. on a Spanish Switch, the lookup will also return "Hello world" because you app hasn't been translated to Spanish yet

Please note that the default locale is not mandatory to have in your app, but it's heavily recommended. Having no default language can lead to people having illegible text on the entire app. It's better to have an UI in English than no UI at all.

In our case, no default language would mean that Spanish users see "main/hello_world", which is not a nice greeting.

### Supported locales

The following locales are currently supported: `ja`, `en-US`, `en-GB`, `fr`, `fr-CA`, `de`, `it`, `es`, `zh-CN`, `zh-Hans`, `zh-Hant`, `zh-TW`, `ko`, `nl`, `pt`, `pt-BR`, `ru`, `es-419`.

## Translation files

To add translation files, start by creating an `i18n` folder in your resources if it's not already here (hint: it should be here, see `Reserved borealis strings` below.

Inside `i18n`, the file structure is the following:
- one folder by locale
- as many JSON files as you want in each folder - files must end with `.json`
- each locale must have the same file names
- the strings must match between the same files of different locales

Each file must contain one top-level JSON "object" (key/value pairs surrounded by `{}`). Inside, you can write all your strings - the key is the string name, the value is the translation of that string.

The string names must not contain the following characters: `/`, `~`, ` ` (whitespace), `#`, `$`, which are JSON Pointer reserved keywords. Numbers are fine.

To use a string in your app, you need to reference the file name followed by a slash and the string name. So if your hello world string is in the file `main.json`, it would be called `main/hello_world` in the code.

You can optionnally nest multiple JSON objects in your translation files. To refer to a nested string in the code, use a slash as a separator.

### Example

If you write the following JSON to `i18n/en-US/main.json`:
```json
{
    "nested": {
        "string": "henlo"
    },
    "simple": "worl"
}
```

You can access "henlo" by getting `main/nested/string`, and "worl" by getting `main/simple`.

Then, to translate that, create a `main.json` in `fr` and write the following content:

```json
{
    "nested": {
        "string": "salut"
    },
    "simple": "monde"
}
```

### Reserved borealis strings

The `brls.json` file contains all the strings reserved by the libs, such as the bottom-right hints ("OK", "Back", "Exit"...). If you don't want your app to look broken, you should copy paste the example `i18n` folder in your resources when creating a new project. Then, delete everything but `brls.json` in every locale folder. It's tedious, I know, but it allows you to translate those texts if you want to.

