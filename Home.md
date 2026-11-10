## 📦 Installation

Please refer to the [Installation Guide](Installation-Guide) for instructions on how to add InputLayers to your Unity project.

## 🧠 General Concept

**InputLayers** is a system built on top of Unity's native [Input System🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/manual/index.html). More specifically, it is meant to extend the functionality and usability of [Input Actions🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/manual/Actions.html) (referred to as _InputActions_ across this documentation).

The following documentation and accompanying guides require a basic understanding of the InputActions system and how it is configured/used. I will try to be as clear as possible, but I strongly recommend that you first familiarize yourself with InputActions before proceeding.

> You can also find a [short video introduction🔗](https://www.youtube.com/watch?v=bXEuzpbGlCI) on YouTube that covers the core concepts and shows them in action.

### What does InputLayers do?

At its core, InputLayers is about letting you easily have multiple systems/UIs/controllers/… react to the same InputAction without:

- Having to manually enable/disable input handling for one system if another has taken over.
- Having to create and configure dozens of [ActionMaps🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) with the same InputActions assigned to them just to manage inputs for all your systems/UIs/controllers/…
- Risking the integrity of your input system anytime a new system or UI is added to the game.

To achieve this, InputLayers lets you configure [Layers](IL_Layer) sorted into [Priorities](IL_PriorityLayer) using a dedicated editor window.  
You then use [LayeredActions](LayeredAction) which belong to a specific Layer in place of the default InputActions.

Each LayeredAction points to a specific InputAction you have created in the default editor window, and will react to the InputAction being triggered.  
However, the LayeredAction will only register the input and take effect if the Layer it is attached to is active.  
At most one layer is the current active layer. Other layers can remain enabled in the stack without receiving input. Within a priority, the most recently activated layer takes over; deactivating it reveals the previous enabled layer.

Priorities simply let you ensure that some layers always take priority over others, regardless of when they were activated. In essence, each priority has its own stack of active layers.

Higher-numbered priorities take precedence. LayeredActions also reject input on the frame a layer becomes active, preventing the same input from immediately passing through to the newly selected layer.


### Examples

The best way to understand how this works and how it can be used is through examples. Let's start with a simple example that doesn't take Priorities into account:

<details><summary><h4>Simple Example</h4></summary>
<blockquote><b>Note:</b> This example is illustrated in the `IL_Sample_Basic` example scene available as an optional element of the InputLayers package.</blockquote>

Let's imagine a simple UI with 2 main components:

1. A simple element that can be interacted with; let's say a circle that appears and disappears when the `Enter` key is pressed.
2. A main menu that can be opened/closed using the `Escape` key, and which contains a single option that can be interacted with using the `Enter` key.

In a "dumb" implementation of this system, if the same InputAction is used for toggling the circle and for activating the option in the main menu; then if the menu is open and no extra safeguard is put in place, **the** `Enter` **key would both toggle the circle and activate the menu option**.

Now let's configure 2 layers using InputLayers:

1. `Base`, the layer we use for our base interactions (here, toggling the circle and opening the menu).
2. `Popup`, the layer that will handle inputs for when the menu is open.

Since LayeredActions are only active when their corresponding layer is active (on top of the stack), we simply have to:

- Start with the Base layer active (using the `Start()` method somewhere in our code).
- Have the actions to open/close our menu respectively enable/disable our `Popup` layer.
- Handle toggling the circle using the `Base` layer.
- Handle activating the menu option using the `Popup` layer.
- Make sure that the action to open/close the menu exists both in the `Base` and `Popup` layers, so it can be both opened and closed.

This will ensure that pressing the `Enter` key will only affect the systems relevant to the system/UI that is currently visible on screen.

---

</details>
<details><summary><h4>Advanced Example (using Priorities)</h4></summary>

Suppose `Gameplay` and `Inventory` are in priority `0`, and `Pause` is in priority `1`:

1. Activate `Gameplay` when the game begins.
2. Activate `Inventory` when its panel opens. It covers `Gameplay` because it was activated later in the same priority.
3. Activate `Pause` when pausing. It covers both lower-priority layers, even if one is activated again afterward.
4. Deactivate `Pause` when resuming. The top enabled layer in priority `0` takes over.
5. Deactivate `Inventory` when closing it to return input to `Gameplay`.

Closing a panel does not deactivate a layer by itself. Connect panel visibility changes to the corresponding `Activate()` and `Deactivate()` calls.

---

</details>
Naturally, it is best to explore the optional example scenes provided with the InputLayers unity package, and experiment with the code. Though the system may initially seem complex, it is in fact quite simple and easy to use.

If you have any questions or need help understanding these core concepts, feel free to [start a discussion](https://github.com/ELowry/Unity_InputLayers_Documentation/discussions/new/choose).

### Usability

InputLayers is designed to work great whether you prefer **using C# directly**, or **using the unity inspector**.

I will go over the basic components of using InputLayers in both scenarios. But first, here is some basic info about how you can configure InputLayers:

#### – Configuration

InputLayers is based around [Priorities](IL_PriorityLayer) and [Layers](IL_Layer).

In order to create and configure these, an editor window is made available in the Unity menu:

You can open this window using the `Window/UI/InputLayers` dropdown menu at the top of Unity.

For more information about using and configuring this window, check out the [Getting Started](Getting-Started) guide.

#### – Unity Inspector

Though InputLayers may be better suited as a C# tool for your code, it can also be entirely used within the Unity Inspector.

This means you can control layers and register layered inputs directly from within the Unity Editor window. Two scripts are made available for this purpose:

##### 📄[`IL_LayerToggle.cs`](IL_LayerToggle)

This script controls a selected layer. It can activate it in `Start()` and deactivate it in `OnDestroy()`, or you can call [`Activate()`](IL_LayerToggle#activate) and [`Deactivate()`](IL_LayerToggle#deactivate) from code or a [UnityEvent🔗](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html).

##### 📄[`IL_LayeredAction.cs`](IL_LayeredAction)

This script exposes a [LayeredAction](LayeredAction) and a UnityEvent in the Inspector.

It lets you assign an InputAction to a layer. Its toggles can activate the layer in `Awake()`, enable the input in `Start()`, and clean up in `OnDestroy()`. Manual methods are also available:

- [`ActivateLayer()`](IL_LayeredActionBase#activatelayer)
- [`DeactivateLayer()`](IL_LayeredActionBase#deactivatelayer)
- [`Enable()`](IL_LayeredActionBase#enable)
- [`Disable()`](IL_LayeredActionBase#disable)
- [`DisableActionMap()`](IL_LayeredActionBase#disableactionmap) _(Removes this wrapper's map registration; disables the map only after its last registration is removed.)_

Hiding or disabling a GameObject does not automatically deactivate its layer. Call `DeactivateLayer()` when closing a panel if the object is not destroyed.

#### – Code

When using InputLayers through code directly, you will mainly be dealing with two elements:

##### 📄[`LayeredAction`](LayeredAction)

By including a serialized LayeredAction field your scripts, the Inspector will expose some dropdowns allowing you to assign a Unity [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) to a specific Layer.

This will allow you to manage both your InputAction directly, and control the associated layer using the LayeredAction's public `_layer` field.

> When multiple LayeredActions share a layer, one owner should activate/deactivate it using an instance, such as `_confirmAction._layer.Activate()` and `_confirmAction._layer.Deactivate()`.

Use [`Enable()`](LayeredAction#enablebool-bool) and [`Disable()`](LayeredAction#disablebool-bool), usually in `Start()` and `OnDestroy()`, to register/unregister InputAction callbacks. Unlike the component's `Enable()`, a plain `LayeredAction.Enable()` does not enable the underlying input unless you pass `enableMap: true` or `enableAction: true`.

Subscribe to [`onPerformedEvent`](LayeredAction#onperformedevent), [`onStartedEvent`](LayeredAction#onstartedevent), or [`onCanceledEvent`](LayeredAction#oncanceledevent) with `Subscribe(callback, false)` and dispose the returned token during cleanup. These are [BindableActions](BindableAction), not C# events. See Unity's [action callbacks](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/manual/Actions.html#action-callbacks) for the phase differences.

This allows you to run some code when the action is performed AND the layer it is assigned to is currently active.

For analog values, use [LayeredAction_Float](LayeredAction_Float), [LayeredAction_Vector2](LayeredAction_Vector2), or [LayeredAction_Vector3](LayeredAction_Vector3). They notify on each selected update tick while input is non-default, and once with the default value when that loop detects input stopping. See [stateful polling behavior](LayeredActionStateful#polling-behavior).

##### 📄[`IL_ScriptableRefs`](IL_ScriptableRefs)

This singleton ScriptableObject stores InputLayers configuration and runtime state. You can use it to:

- React to events such as [`r_onActiveLayerChanged`](IL_ScriptableRefs#r_onactivelayerchanged) or [`r_onCurrentPriorityLayerChanged`](IL_ScriptableRefs#r_oncurrentprioritylayerchanged).
- Access core systems such as the `r_priorities` list which contains the hierarchy of priorities/layers defined in the main InputLayers configuration window.
- Check what layers/priorities are currently active using [`r_activeLayer`](IL_ScriptableRefs#r_activelayer) and [`r_activePriorityLayer`](IL_ScriptableRefs#r_activeprioritylayer).

> **Note:** Members starting with `r_` are static (for example, `IL_ScriptableRefs.r_activeLayer`). Instance methods use `Instance`, as in `IL_ScriptableRefs.Instance.GetLayerByName("Base")`. The editor-only `GetLayerNames()` method is also static despite having no `r_` prefix.

## 💡 Guides & Tips

##### 📖[Installation Guide](Installation-Guide)

The steps on how to install InputLayers.

##### 📖[Getting Started](Getting-Started)

Covers all the basic ways to use InputLayers.

##### 📖[Extra Resources](Extra-Resources)

Describes some of the underlying systems used by InputLayers that you may wish to make use of.

## 🛠️ Codebase

Core InputLayers scripts are stored under `Assets/Lowry/UI/InputLayers/_Scripts/`, including its `Stateful` and `ScriptableObjects` subfolders:

##### 📄[`IL_LayeredAction.cs`](IL_LayeredAction)

##### 📄[`IL_LayeredActionStateful.cs`](IL_LayeredActionStateful)

##### 📄[`IL_LayeredAction_Float.cs`](IL_LayeredAction_Float)

##### 📄[`IL_LayeredAction_Vector2.cs`](IL_LayeredAction_Vector2)

##### 📄[`IL_LayeredAction_Vector3.cs`](IL_LayeredAction_Vector3)

##### 📄[`IL_LayeredActionBase.cs`](IL_LayeredActionBase)

##### 📄[`IL_LayerToggle.cs`](IL_LayerToggle)

##### 📄[`InputLayer.cs`](InputLayer)

##### 📄[`LayeredAction.cs`](LayeredAction)

##### 📄[`LayeredActionStateful.cs`](LayeredActionStateful)

##### 📄[`LayeredAction_Float.cs`](LayeredAction_Float)

##### 📄[`LayeredAction_Vector2.cs`](LayeredAction_Vector2)

##### 📄[`LayeredAction_Vector3.cs`](LayeredAction_Vector3)

##### 📄[`LayeredUnityAction.cs`](LayeredUnityAction)

##### 📄[`IL_Action.cs`](IL_Action)

##### 📄[`IL_Layer.cs`](IL_Layer)

##### 📄[`IL_PriorityLayer.cs`](IL_PriorityLayer)

##### 📄[`IL_ScriptableRefs.cs`](IL_ScriptableRefs)

##### 📄[`IL_InputLayersRuntimeManager.cs`](IL_InputLayersRuntimeManager)

All other included files are dependencies, custom editor displays, and tools used for the sample scenes that you are unlikely to need to interact with directly.
