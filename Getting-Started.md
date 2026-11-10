## ✋🏻 Preamble

This guide assumes you have followed the [Installation Guide](Installation-Guide) and read [what InputLayers does](Home#what-does-inputlayers-do).

If you encounter any issues during installation, please feel free to [ask for help](https://github.com/ELowry/Unity_InputLayers_Documentation/discussions/new?category=help) before proceeding with this guide.

## 🏗️ Configuration

Before actually implementing anything, the first step of using InputLayers should be to plan out how you wish to make use of it.

In other words: **how will you configure your layers and set their priorities according to your project's specific needs?**

Here is an example of how to approach this question:

1. Try to identify all the different UIs or components of your project that will need to react to user inputs.
    - The goal is to ensure that each of these components should be the only one to receive inputs at all when it is active (_aka._ input exclusivity).
    - In the case of UIs, this should include each popup, tab, panel, _etc._ as long as they are meant to receive input exclusivity.
    - Other examples of components may include multiple characters that can be controlled separately, or switching between two control schemes for a given character/entity.
2. Identify which ones will need to always take precedent (or "cover up") over others.
    - These groups will become your [Priorities](IL_PriorityLayer).
    - If you are unsure whether you need to make use of priorities, do not worry; you can easily rearrange layers down the line.

Each component will then require a uniquely named [Layer](IL_Layer) placed into a specific [Priorities](IL_PriorityLayer) level, as explained below; but first, we must prepare actual inputs using the built-in Unity system:

### Preparing [ActionMaps🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html)

InputLayers is designed to make use of Unity's [InputSystem🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@latest) regardless of how you wish to configure it. However, you will still need to use it to configure the actual inputs you wish to make use of before being able to assign them to InputLayers through the built-in UI.

This system is based around creating [InputActionMaps🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) that contain your input configurations; and though there are no set rules on how to best do this, here are a few things to keep in mind about using them with InputLayers:

- InputLayers is designed to let you use a single [Action🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/manual/Actions.html) for a given input, and re-use it across multiple layers.
    - So for example, if you use `Enter`/`×`/`□` for your "validation" input; you can configure it as a single [Action🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/manual/Actions.html) that will be used for `yes`/`continue`/`confirm`/`next` across all of your UIs.
- Inspector components enable the InputActionMap by default. In your own code, `LayeredAction.Enable()` only registers callbacks unless you pass `enableMap: true` or `enableAction: true`, or enable the input elsewhere. See [Enable](LayeredAction#enablebool-bool).
- [IL_Action](IL_Action) references InputActions and maps by GUID, so renaming them does not invalidate the reference. Deleting and recreating them gives them new IDs and requires reassignment. Layers, by contrast, are referenced by name; renaming a layer requires updating its [InputLayer](InputLayer) references.

### Setting up Layers

You are now ready to start setting up your [Layers](IL_Layer) and [Priorities](IL_PriorityLayer)!

In order to create and configure these, an editor window is made available in the dropdown menu at the top of Unity under `Window/UI/InputLayers`:

![Window/UI/InputLayers dropdown menu in Unity](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/5a8351e8-677b-401b-a79b-07c25af995f1)

This will open up the InputLayers configuration window:

![Default InputLayers configuration window](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/4297067e-bee0-492c-a9ab-28689ecb58ba)

Above is the default configuration for InputLayers. This configuration is designed for use in the included _sample scenes_. Unless you wish to explore these scenes to better understand how InputLayers can be used; you should now clear everything but the `IL_ScriptableRefs` reference. and start configuring your own setup:

1. In the following section, reference the [InputActionAssets🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionAsset.html) containing the maps you configured.  
   ![Empty action map references panel](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/7878a23c-941f-4f30-93f0-1adf9f5ddab9)
    - You may reference however many you wish.
2. In the `Layers` section, you should set up the number of [PriorityLayers](IL_PriorityLayer) you wish to use by clicking the `+` button in the bottom right:  
   ![Empty Layers panel](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/6d340d23-0626-4658-bc1c-4edfd5a80440)
3. Within a given [PriorityLayer](IL_PriorityLayer), add an [IL_Layer](IL_Layer) using the dedicated button. An [InputLayer](InputLayer) field in a script references one of these configured layers by name:  
   ![Adding an InputLayer to a PriorityLayer](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/ff56d553-2e7e-402d-9bce-33b099d74c85)
4. Name your layer:  
   ![Namng an InputLayer](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/a748a61b-3ac8-45b0-9ac6-20f963238482)
    - **_Important_: each layer must have a unique name.** Higher-numbered priorities take precedence over lower-numbered priorities.

A completed setup will look something like this (but probably with many more layers):

![InputLayers configuration example](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/b8043f60-4d32-4442-9314-e6d391c4c6e5)

## ✅ Actually Using It

InputLayers is now fully configured and ready to use. The next step is going to be setting up [LayeredActions](LayeredAction) for your UIs and components so they can properly react to inputs whenever their corresponding [InputLayer](InputLayer) is active.

There are two approaches to doing this: you can either set them up for use directly using Unity's inspector, or you can simply include [LayeredActions](LayeredAction) as properties inside your own scripts.

If you prefer to keep input handling in your scripts, use [the second option](#-option-2-code).

### – OPTION 1: Unity Inspector

This step is quite straightforward: for every button or object that you wish to trigger with inputs filtered by InputLayers, simply add the [`IL_LayeredAction.cs`](IL_LayeredAction) component to it.

![The default IL_LayeredAction inspector implementation](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/b0199234-29eb-4ebb-98e0-7ffd28d5bafe)

The `Layered Action` section will allow you to select one of the [InputActions🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) and one of the [InputLayers](InputLayer) that you previously configured.  
Whenever the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) is triggered, it will execute the `OnEventTriggered()` [UnityEvent🔗](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html) below **_IF_** the selected [InputLayers](InputLayer) is **active**.

> For more information regarding the `Action Event Type` dropdown; please refer to the Unity InputSystem documentation on [Action Callbacks🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/manual/Actions.html#action-callbacks).

The toggles can activate the layer in `Awake()`, enable the wrapper and input in `Start()`, and clean up in `OnDestroy()`. You can also control them manually using the following methods:

- [`ActivateLayer()`](IL_LayeredActionBase#activatelayer)
- [`DeactivateLayer()`](IL_LayeredActionBase#deactivatelayer)
- [`Enable()`](IL_LayeredActionBase#enable)
- [`Disable()`](IL_LayeredActionBase#disable)
- [`DisableActionMap()`](IL_LayeredActionBase#disableactionmap) _(Removes this wrapper's map registration. The component's `Enable()` enables the map; `LayeredAction.Enable()` with no arguments does not.)_

> To control a layer without an action, use the [`IL_LayerToggle.cs`](IL_LayerToggle) component. It activates in `Start()` and deactivates on destruction by default. Neither component automatically deactivates its layer when the GameObject is merely hidden or disabled.

### – OPTION 2: Code

When using InputLayers through code directly, for each script in which you wish to react to inputs filtered by InputLayers, simply include a serialized [`LayeredAction`](LayeredAction) field like so:

```csharp
// Example:
[SerializeField]
private LayeredAction _confirmAction;
```

This will give you the following view in the inspector:

![A LayeredAction parameter as displayed within a custom script](https://github.com/ELowry/Unity_InputLayers_Documentation/assets/7792033/88a26e0c-de09-4608-9522-38c3d72e7d5d)

By including a serialized LayeredAction field your scripts, the Inspector will expose some dropdowns allowing you to assign a Unity [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) to a specific Layer.

This will allow you to manage both your InputAction directly, and control the associated layer using the LayeredAction's public [`_layer`](LayeredAction#_layer) field:

The [`_action`](LayeredAction#_action) field selects the InputAction, and [`_layer`](LayeredAction#_layer) selects its layer. Unlike the Inspector component, a plain `LayeredAction` field has no `OnEventTriggered` UnityEvent. Subscribe to its bindable fields in code instead.

Register InputAction callbacks with [`Enable()`](LayeredAction#enablebool-bool) and remove them with [`Disable()`](LayeredAction#disablebool-bool), usually in `Start()` and `OnDestroy()`. Enable the underlying input explicitly if nothing else owns it:

```csharp
// Example
private void Start()
{
   _confirmAction.Enable(enableAction: true);
}
private void OnDestroy()
{
   _confirmAction.Disable();
}
```

Use `Subscribe(callback, false)` on the following [BindableAction](BindableAction) fields. Save the returned `IDisposable` token for cleanup. Passing `false` avoids an immediate callback with the stored context:

- [`onPerformedEvent`](LayeredAction#onperformedevent)
- [`onStartedEvent`](LayeredAction#onstartedevent)
- [`onCanceledEvent`](LayeredAction#oncanceledevent)

```csharp
// Example
private System.IDisposable _confirmSubscription;

private void Start()
{
   //...
   _confirmAction._layer.Activate(); // Optionally ensure the layer is enabled if it wasn't elsewhere
   _confirmSubscription = _confirmAction.onPerformedEvent.Subscribe(OnConfirmActionPressed, false);
}

private void OnDestroy()
{
   //...
   _confirmSubscription?.Dispose();
   _confirmAction._layer.Deactivate();
}

private void OnConfirmActionPressed(UnityEngine.InputSystem.InputAction.CallbackContext context)
{
   // This will execute when the action is performed.
}
```

> For more information about this system, please refer to the Unity InputSystem documentation on [Action Callbacks🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/manual/Actions.html#action-callbacks).

With this done, your code registered to one of these events will run when the action is performed **_AND_** the layer it is assigned to is **currently active**.

To activate/deactivate the [InputLayer](InputLayer) itself, use [`_confirmAction._layer.Activate()`](InputLayer#activate) and [`_confirmAction._layer.Deactivate()`](InputLayer#deactivate):

```csharp
// Example
private void Start()
{
   _confirmAction._layer.Activate();
   //...
}
private void OnDestroy()
{
   //...
   _confirmAction._layer.Deactivate();
}
```

> If you have multiple [LayeredActions](LayeredAction) assigned to the same [InputLayer](InputLayer), then you will only need to call these methods once, and not for each individual [LayeredAction](LayeredAction).

#### Complete Example

```csharp
using System;
using Lowry.UI.InputLayers;
using UnityEngine;
using UnityEngine.InputSystem;

public class ConfirmInput : MonoBehaviour
{
    [SerializeField] private LayeredAction _confirmAction;
    private IDisposable _confirmSubscription;

    private void Start()
    {
        _confirmSubscription = _confirmAction.onPerformedEvent.Subscribe(OnConfirmActionPressed, false);
        _confirmAction._layer.Activate();
        _confirmAction.Enable(enableAction: true);
    }

    private void OnDestroy()
    {
        _confirmSubscription?.Dispose();
        _confirmAction.Disable();
        _confirmAction._layer.Deactivate();
    }

    private void OnConfirmActionPressed(InputAction.CallbackContext context)
    {
        // Handle confirmation here.
    }
}
```

Only the owner of a shared layer should activate/deactivate it. This example leaves the InputAction enabled on cleanup so it does not disable other wrappers sharing that input. If your script owns the InputAction exclusively, you can use `Disable(disableAction: true)` instead.

The active-layer check rejects input on the frame that layer is activated. It begins accepting input on a later frame, provided no higher-priority layer covers it.

#### Handling Clicks

UI buttons can call the same application handler as an InputAction. Check the layer before calling that handler:

Merge these fields and method bodies into the complete example above. This assumes a `UIDocument` whose visual tree contains a button named `Confirm`.

```csharp
using UnityEngine.UIElements;

[SerializeField] private UIDocument _document;
private Button _confirmButton;

private void Start()
{
   //...
   _confirmButton = _document.rootVisualElement.Q<Button>("Confirm");
   if (_confirmButton != null)
   {
       _confirmButton.clicked += OnConfirmButtonClicked;
   }
}
private void OnDestroy()
{
   if (_confirmButton != null)
   {
       _confirmButton.clicked -= OnConfirmButtonClicked;
   }
   //...
}

private void OnConfirmButtonClicked()
{
   if (_confirmAction._layer._isActive)
   {
       OnConfirmActionPressed(default);
   }
}
```

This will ensure that even click inputs will only be processed if the correct layer is active.

The wrapper also exposes [`PerformAction()`](LayeredAction#performactioninputactioncallbackcontext), [`StartAction()`](LayeredAction#startactioninputactioncallbackcontext), and [`CancelAction()`](LayeredAction#cancelactioninputactioncallbackcontext). These notify subscribers whenever the layer check passes, even for repeated parameterless calls.

#### Checking a Layer's Status

In some cases, you may wish to check whether an [InputLayer](InputLayer) is active before running some code. This can be achieved in 2 ways:

##### – Checking an action's layer status

If you have a specific [LayeredAction](LayeredAction) you wish to check with, you can simply do this:

```csharp
// Example
if(_confirmAction._layer._isActive)
{
   // This code will only run when the corresponding layer is active.
}
```

##### – Reacting to active layer changes

Or, use the singleton [IL_ScriptableRefs](IL_ScriptableRefs) to react to active-layer or priority changes through [`r_onActiveLayerChanged`](IL_ScriptableRefs#r_onactivelayerchanged) and [`r_onCurrentPriorityLayerChanged`](IL_ScriptableRefs#r_oncurrentprioritylayerchanged). These are also bindable values: subscribe with `Subscribe` and dispose the returned token.

```csharp
// Example
private System.IDisposable _layerSubscription;

private void Start()
{
   _layerSubscription = IL_ScriptableRefs.r_onActiveLayerChanged.Subscribe(OnActiveInputlayerChanged, false);
}
private void OnDestroy()
{
   _layerSubscription?.Dispose();
}

private void OnActiveInputlayerChanged(IL_Layer layer)
{
   // React to the selected layer. This does not mean its activation-frame
   // input guard has elapsed.
}
```

Both selected values and their bindable caches are synchronized before transition callbacks run. Layer activation/deactivation events precede the bindable change notifications. Do not synchronously activate/deactivate layers or throw from these handlers; defer further layer changes until the transition completes. See [transition callbacks](IL_ScriptableRefs#transition-callbacks).

#### Stateful Actions (Continuous Input)

For inputs that need to be read continuously (sticks, triggers, etc.), you can use "Stateful" actions instead of standard `LayeredAction` fields:

- `LayeredAction_Float` for `float` values.
- `LayeredAction_Vector2` for `Vector2` values.
- `LayeredAction_Vector3` for `Vector3` values.

These poll input in the selected update loops while their layer is active. Choose the loops using the serialized `_updateMode` flags in the Inspector. The [runtime manager](IL_InputLayersRuntimeManager) is created automatically when needed.

`onValueUpdated`, `onValueUpdatedFixed`, and `onValueUpdatedLate` notify on every selected tick while input is non-default, including while a stick is held steady. Each loop independently sends one default-value notification when it detects input stopping, the layer becoming inactive, or the InputAction being disabled. Calling `Disable()` clears cached values silently. See [LayeredActionStateful](LayeredActionStateful) for details.
