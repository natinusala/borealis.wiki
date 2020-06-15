In borealis, elements on screen are called "views": text, buttons, lists, tabs, layouts... Every application is made of a view tree, rooting from one "big" view all the way through the smallest ones (labels, buttons...).

Each view is either:
- a view "group" containing other views (like `BoxLayout`), making a node in the tree
- a single view (like `Button`), making a leaf in the tree

We call "parent <-> child" the relation between a view and its containing view in the tree.

To write a borealis application, you start by creating every view. The recommended way to do so is to inherit the parent view class and add your stuff here. 

For instance if your app uses tabs, you want to create one custom class for the `TabFrame` in which you add your tabs. Each tab is going to be an instance of another custom class of yours - one for each tab. In each of those classes, you will add the components of the corresponding tab, and so on and so on until everything is defined.

Here's what a simple tab app would look like (custom class name: super class):

```
- MainFrame: TabFrame
    - WelcomeTab: List
        - list items...
    - BrowserTab: BoxLayout
        - box layout items...
    - AboutTab: View
        - custom about page layout
```

You are not _forced_ to create one class per component in your app but it's the cleanest way to sort things in the code. You can create and assemble views as you want, like the example app does.