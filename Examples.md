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

Note that ALL Palt elements should have a Name property, unless you're creating a custom component!

Then, we're calling the `root:render` function. This... renders... I mean what else did you expect it to do, solve world hunger?

This takes in the provided Palt element and renders it to the root.

Now, execute the code and you should see a TextLabel saying "Hello! How are you doing today?" if everything worked normally!

Congrats! You just made your first Palt UI!

# Palt Components
As you have seen in the last tutorial, we made a Palt component using this:
```
local hello = Palt.createElement("TextLabel", {Name = "Hello", Text = "Hello! How are you doing today?"}, {})
```
We created a variable and stored a Palt element inside of it.

Now, this is cool and all, but it lacks reusability, and that's the whole point of React/Palt.

The solution?

**Custom Components!**

Here's a basic Palt custom component:
```
function Hello(props)
    return Palt.createElement("TextLabel", {Name = "Hello", Text = "Hello! How are you doing today?"}, {})
end
```
_Functions?_

Yes, functions. Just like in React, Palt lets you make components using functions.

You may see that there is a `props` parameter in the Hello function. Those are the properties specified.

The parameter is **mandatory, even if you don't use properties in the component**!

***

So we have just made a function, but Palt doesn't know what to do with it!

We can't just type in `Palt.createElement("Hello", {}, {})`, Palt doesn't know that the Hello function even exists!

Solution: `Palt.defineElement()`!

Basically, this tells Palt "Oi Palt! There's a new element in town, so if the tag is the custom element then make it the custom element!"

The usage is as follows:
```
Palt.defineElement("Hello", Hello)
```
The 1st parameter is the custom component's tag. Self-explanatory.

The second parameter though, can be misleading. It is not a variable, but a function. You pass in a **FUNCTION** with a `props` parameter and return type of PaltComponents.

***

Now, after defining the element **only now** can we type in `Palt.createElement("Hello", {}, {})`.

_Note that we didn't put a Name property, since this is a custom component and does not represent a GuiObject!_

Now put it all together and type this in:
```
root:render(Palt.createElement("Hello", {}, {}))
```
Execute it and it should be the same exact UI as before.

You can use Custom Components to make making UI easier!

# Hooks
Hooks are a way of updating UI automatically.

Create a hook using `Palt.createHook("hook id", (hook's default value))`.

This tells Palt: "Palt, add this hook to your list and have it ready for use!"

Afterwards, from anywhere you can type in `Palt.setHook("hook id", (hook value))` or `Palt.getHook("hook id")`.

setHook usage:
```
Palt.setHook("Coins", 5)
```
getHook usage:
```
print("User coins: "..Palt.getHook("Coins"))
```

But what about using it in UI?

If you do this in a element's properties:
```
Text = Palt.getHook("Coins")
```
the property won't update!

The way to make UI update is by adding a prefix to properties and setting the property value to the hook's id, like this:
```
["hook.Text"] = "Coins"
```
Now the text will automatically update according to the Coins hook!

# Events
With what you know right now, there's no way to make buttons work, because you can't make events!

But there is a solution.

See this code:
```
Palt.createElement("TextButton", {
    Name = "Button",
    ["Palt.MouseButton1Down"] = function()
        print("Button pressed!")
    end
}, {})
```
**I'm familiar with the Name property, but the Palt.MouseButton1Down property doesn't exist, doesn't it?**

You're right. It doesn't exist. But it is a Palt event declaration!

Basically, to tie events to a certain element, you create a property with the prefix "Palt." and the event name.

The property value then can be the function to be executed.

The events are not just limited to the mouse click event, it's all of the ROBLOX events that can be attached to the UI object, like:

- MouseEnter
- MouseLeave
- MouseStay
- MouseButton1Down
- MouseButton1Up
- MouseButton2Down

and more!

(Note that some events are specific to certain object types only.)