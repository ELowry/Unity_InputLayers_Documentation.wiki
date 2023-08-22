## ✋🏻 Preamble

This guide will consider that you have just followed the [Installation Guide](Installation-Guide), and understand the basic concept of what InputLayres is meant to achieve as described [here](../wiki#what-does-inputlayers-do).

If you encounter any issues during installation, please feel free to [ask for help](../discussions/new?category=help) before proceeding with this guide.

## 🏗️ Configuration

Before actually implementing anything, the first step of using InputLayers should be to plan out how you wish to make use of it.

In other words: **how will you configure your layers and set their priorities according to your project's specific needs?**

Here is an example of how to approach this question:
1. Try to identify all the different UIs or components of your project that will need to react to user inputs.
   * The goal is to ensure that each of these components should be the only one to receive inputs at all when it is active (*aka.* input exclusivity).
   * In the case of UIs, this should include each popup, tab, panel, *etc.* as long as they are meant to receive input exclusivity.
   * Other examples of components may include multiple characters that can be controlled separately, or switching between two control schemes for a given character/entity.
2. Identify which ones will need to always take precedent (or "cover up") over others.
   * These groups will become your [Priorities](IL_PriorityLayer).
   * If you are unsure whether you need to make use of priorities, do not worry; you can easily rearrange layers down the line.

Each component will then require a uniquely named [Layer](IL_Layer) placed into a specific [Priorities](IL_PriorityLayer) level, as explained below; but first, we must prepare actual inputs using the built-in Unity system:

### Preparing [ActionMaps🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/api/UnityEngine.InputSystem.InputActionMap.html)

InputLayers is designed to make use of Unity's [InputSystem🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@latest) regardless of how you wish to configure it. However, you will still need to use it to configure the actual inputs you wish to make use of before being able to assign them to InputLayers through the built-in UI.

This system is based around creating [InputActionMaps🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/api/UnityEngine.InputSystem.InputActionMap.html) that contain your input configurations; and though there are no set rules on how to best do this, here are a few things to keep in mind about using them with InputLayers:
* InputLayers is designed to let you use a single [Action🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/Actions.html) for a given input, and re-use it across multiple layers.
   * So for example, if you use `Enter`/`×`/`□` for your "validation" input; you can configure it as a single [Action🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/Actions.html) that will be used for `yes`/`continue`/`confirm`/`next` across all of your UIs.
* All [Actions🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/Actions.html) will automatically have [their `Enable()` and `Disable()` methods](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/Actions.html#using-actions) called by the InputLayers system; so you will not usually be handling this manually.
* InputLayers uses [Action🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/Actions.html) names as a reference; so if you rename any; it may break your InputLayers configuration.<br/>**This *could* lead to having to manually reassign every [LayeredAction](IL_LayeredAction) you have configured in your project.**

### Setting up Layers

You are now ready to start setting up your [Layers](IL_Layer) and [Priorities](IL_PriorityLayer)!

In order to create and configure these, an editor window is made available in the dropdown menu at the top of Unity under `Window/UI/InputLayers`:

![Window/UI/InputLayers dropdown menu in Unity](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/5a8351e8-677b-401b-a79b-07c25af995f1)

This will open up the InputLayers configuration window:

![Default InputLayers configuration window](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/4297067e-bee0-492c-a9ab-28689ecb58ba)

Above is the default configuration for InputLayers. This configuration is designed for use in the included *sample scenes*. Unless you wish to explore these scenes to better understand how InputLayers can be used; you should now clear everything but the `IL_ScriptableRefs` reference. and start configuring your own setup:
1. In the following section, you should reference the [ActionMaps🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/api/UnityEngine.InputSystem.InputActionMap.html) that you have configured.<br/>![Empty action map references panel](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/7878a23c-941f-4f30-93f0-1adf9f5ddab9)
   * You may reference however many you wish.
2. In the `Layers` section, you should set up the number of  [PriorityLayers](IL_PriorityLayer) you wish to use by clicking the `+` button in the bottom right:<br/>![Empty Layers panel](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/6d340d23-0626-4658-bc1c-4edfd5a80440)
3. Within a given PriorityLayer[IL_PriorityLayer], you can then add an [InputLayer](IL_InputLayer) using the dedicated button:<br>![Adding an InputLayer to a PriorityLayer](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/ff56d553-2e7e-402d-9bce-33b099d74c85)
4. Name your layer:<br/>![Namng an InputLayer](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/a748a61b-3ac8-45b0-9ac6-20f963238482)
   * ***Important*: each player <u>must</u> have a unique name.**

A completed setup will look something like this (but probably with many more layers):

![InputLayers configuration example](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/b8043f60-4d32-4442-9314-e6d391c4c6e5)

## ✅ Actually Using It

***[WIP]***

![The default IL_LayeredAction inspector implementation](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/b0199234-29eb-4ebb-98e0-7ffd28d5bafe)

![A LayeredAction parameter as displayed within a custom script](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/88a26e0c-de09-4608-9522-38c3d72e7d5d)
