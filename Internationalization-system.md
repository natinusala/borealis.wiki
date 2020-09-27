The library comes with a internationalization / localisation / translation system (call it whatever you want, I will use "i18n" in this page). It allows you to define all the strings of your app in separate files, outside of the code, and swap the set of strings used depending on the system _locale_ (language + country).

So far, only the Switch platform is able to detect current locale; PC platform is hardcoded to always use the default one.

_The default locale is `en-US`._

## How does it work ?

You start by defining a set of _strings_, in one or more files. A string is a (localized) piece of text, identified by its _name_. Every locale has the same strings - the name and hierarchy are the same, but the values of the strings are obviously different (because it's localized).

Don't worry, we'll see later how to add strings to your app.

In the code, you use strings by their names. The system takes care of finding the corresponding text depending on the system current locale.

The lookup order of strings is the following:
1. current system language
2. default locale
3. string name as a fallback

## Example

Let's consider that you have the string `main/hello_world` on the two locales English and French:
1. on an English Switch, the lookup will return "Hello world"
2. on a French Switch, the lookup will return "Bonjour 🥖"
3. on a Spanish Switch, the lookup will also return "Hello world" because you app hasn't been translated to Spanish yet

Please note that the default locale is not mandatory to have in your app, but it's heavily recommended. Having no default language can lead to people having illegible text on the entire app. It's better to have an UI in English than no UI at all.

In our case, no default language would mean that Spanish users see "main/hello_world", which is not a nice greeting.