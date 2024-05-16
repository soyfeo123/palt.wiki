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

