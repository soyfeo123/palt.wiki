This assumes you have followed the "Getting Started" section of README.md.
# Getting Started

Welcome to Palt!
This series of tutorials will teach your the basics of Palt.

# The Roots
A root is where the Virtual DOM renders whenever a hook updates/whenever root:update is called.

To create one, you first must create a Root GUIObject.

In your StarterGui folder, create a ScreenGui object called "Root". (The name can be anything, it's just... we want to copy react lol)

Then, create a LocalScript at the root of StarterGui and import the Palt module (see Getting Started in README.md).

Now comes some CODE!!!

Write this line down:
```
local root = Palt.createRoot(script.Parent.Root)
```
This initializes the root. Now whenever you call the :render function inside of that root, the UI will render in script.Parent.Root.

Time for some UI:
```
local hello = Palt.createElement("TextLabel", {Name = "Hello", Text = "Hello! How are you doing today?"}, {})
root:render(hello)
```
**Woah woah woah woah, what is this!?**
Don't you worry. I'll explain.

As you can see, we're calling the `createElement` function. This creates... well... an element. It is the Palt equivalent of `React.createElement`.

That function takes in 3 arguments, the first one being the Tag (aka the custom component name or GuiObject name), the second one being the properties, and the last one being children, a table of Palt elements to be nested inside of the element.

Note that ALL Palt elements should have a Name property!

Then, we're calling the `root:render` function. This... renders... I mean what else did you expect it to do, solve world hunger?

This takes in the provided Palt element and renders it to the root.

Now, execute the code and you should see a TextLabel saying "Hello! How are you doing today?" if everything worked normally!

Congrats! You just made your first Palt UI!