**Namespace:** `Lowry.UI.InputLayers`

```csharp
public sealed class IL_LayeredAction : IL_LayeredActionBase<LayeredAction>
```

> Extends the [IL_LayeredActionBase](IL_LayeredActionBase) class, which it inherits most of its configuration and workflow logic from.

> **For use in the Inspector only.**  
> Allows the use of [LayeredAction](LayeredAction)s in the Unity inspector.

## 💡General Information

This script is designed to expose a [LayeredAction](LayeredAction) in the Unity Inspector.

It lets you assign a Unity [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputAction.html) to a specific [IL_Layer](IL_Layer), and then control both the layer and InputAction through configuring its [fields](#fields) in the inspector and by calling its public [methods](#methods).

Along with the [IL_LayerToggle](IL_LayerToggle) script, it lets you make full use of InputLayers directly from within the Unity Editor interface.

## 📄Properties

### \_\_layeredAction

```csharp
protected override LayeredAction __layeredAction { get; }
```

> Overrides the base class property to provide the explicitly assigned [\_layeredAction](#_layeredaction) to its inherited workflow methods.

## 📄Fields

### \_layeredAction

```csharp
private LayeredAction _layeredAction;
```

> Defines the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputAction.html) that will trigger the [\_onEventTriggered](#_oneventtriggered) IF the correct [IL_Layer](IL_Layer) is active.

### \_eventTypeUsed

```csharp
private ActionEventType _eventTypeUsed = ActionEventType.performed;
```

> Determines whether [\_onEventTriggered](#_oneventtriggered) will trigger when the [\_layeredAction](#_layeredaction)'s [onStartedEvent](LayeredAction#onStartedEvent), [onPerformedEvent](LayeredAction#onPerformedEvent) or [onCanceledEvent](LayeredAction#onCanceledEvent) is called.

### \_onEventTriggered

```csharp
private UnityEvent _onEventTriggered;
```
> Will be triggered when [\_layeredAction](#_layeredaction)'s event corresponding to the value of [\_eventTypeUsed](#_eventtypeused) is called IF its corresponding [IL_Layer](IL_Layer) is active.

> Will be triggered when [\_layeredAction](#_layeredaction)'s event corresponding to the value of [\_eventTypeUsed](#_eventtypeused) is called IF its corresponding [IL_Layer](IL_Layer) is active.

*(See [IL_LayeredActionBase](IL_LayeredActionBase#fields) for the extensive list of inherited inspector configuration fields).*

## 📄Methods

*(See [IL_LayeredActionBase](IL_LayeredActionBase#methods) for the documentation of inherited lifecycle methods, including `Enable()`, `Disable()`, `ActivateLayer()`, `DisableActionMap()` and more).*

### EnableWithParameters(bool, bool)

```csharp
public override void EnableWithParameters (bool enableActionMap, bool enableInputAction)
```

> Enables this script's <see cref="_layeredAction"/> and registers the appropriate event based on <see cref="_eventTypeUsed"/>.
>
> **Parameters:**
>
> - **enableActionMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be enabled.  
> The map will remain enabled as long as [LayeredAction](LayeredAction)s that belong to it are enabled.
> - **enableInputAction**: If `true`, the action will be "manually" enabled.

### DisableWithParameters(bool, bool)

```csharp
public override void DisableWithParameters (bool disableActionMap, bool disableInputAction)
```

> Disables this script's <see cref="_layeredAction"/> and unregisters the appropriate event based on <see cref="_eventTypeUsed"/>.
>
> **Parameters:**
>
> - **disableActionMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be disabled.  
> The map will remain enabled as long as [LayeredAction](LayeredAction)s that belong to it are enabled.
> - **disableInputAction**: If `true`, the action will be "manually" disabled.

### OnEventTriggered(CallbackContext)

```csharp
private void OnEventTriggered (CallbackContext context)
```

> Triggered when [\_layeredAction](#_layeredaction) is triggered. This method is used as the listener for the internal `LayeredAction` events and invokes the [\_onEventTriggered](#_oneventtriggered) UnityEvent.

## 📄Enums

### ActionEventType

```csharp
public enum ActionEventType
{
	started,
	performed,
	canceled
}
```

> Used to select the type of [LayeredAction](LayeredAction) delegates this script should call the [\_onEventTriggered](#_oneventtriggered) UnityEvent for in the inspector.
