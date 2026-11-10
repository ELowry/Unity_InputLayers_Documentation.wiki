**Namespace:** `Lowry.UI.InputLayers`

```csharp
public sealed class IL_LayeredAction : IL_LayeredActionBase<LayeredAction>
```

> Extends the [IL_LayeredActionBase](IL_LayeredActionBase) class, which it inherits most of its configuration and workflow logic from.

> **Designed for Inspector-based use.**  
> Allows the use of [LayeredAction](LayeredAction)s in the Unity inspector.

## 💡General Information

This script is designed to expose a discrete [LayeredAction](LayeredAction) in the Unity Inspector.

It lets you assign a Unity [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) to a specific [IL_Layer](IL_Layer), and then control both the layer and InputAction through configuring its [fields](#fields) in the inspector and by calling its public [methods](#methods).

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

> Defines the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) that will trigger the [\_onEventTriggered](#_oneventtriggered) IF the correct [IL_Layer](IL_Layer) is active.

### \_eventTypeUsed

```csharp
private ActionEventType _eventTypeUsed = ActionEventType.performed;
```

> Selects whether [\_onEventTriggered](#_oneventtriggered) responds to notifications from [onStartedEvent](LayeredAction#onstartedevent), [onPerformedEvent](LayeredAction#onperformedevent), or [onCanceledEvent](LayeredAction#oncanceledevent). Repeated equal contexts still notify through `BindableAction.Invoke`.

### \_onEventTriggered

```csharp
private UnityEvent _onEventTriggered;
```

> Invoked when the selected bindable action notifies its subscribers while the corresponding layer is active.

### _actionSubscription

```csharp
private IDisposable _actionSubscription;
```

> Tracks subscription to the underlying layered action event for safe disposal.

_(See [IL_LayeredActionBase](IL_LayeredActionBase#fields) for the extensive list of inherited inspector configuration fields)._

## 📄Methods

_(See [IL_LayeredActionBase](IL_LayeredActionBase#methods) for the documentation of inherited lifecycle methods, including `Enable()`, `Disable()`, `ActivateLayer()`, `DisableActionMap()` and more)._

### EnableWithParameters(bool, bool)

```csharp
public override void EnableWithParameters (bool enableActionMap, bool enableInputAction)
```

> Disposes the previous forwarding subscription, subscribes to the selected [BindableAction](BindableAction) without invoking the callback immediately, then enables [\_layeredAction](#_layeredaction). Repeated calls do not duplicate the forwarding subscription.
>
> **Parameters:**
>
> - **enableActionMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be enabled.  
>   The wrapper is registered with `IL_ScriptableRefs.AddMap`, which enables all actions in the map on a new registration.
> - **enableInputAction**: If `true` and `enableActionMap` is `false`, enables the individual InputAction.

### DisableWithParameters(bool, bool)

```csharp
public override void DisableWithParameters (bool disableActionMap, bool disableInputAction)
```

> Disposes the saved subscription token and unregisters [\_layeredAction](#_layeredaction)'s InputAction callbacks.
>
> **Parameters:**
>
> - **disableActionMap**: If `true`, removes this wrapper's map registration. The map is disabled only when its last registration is removed.
> - **disableInputAction**: If `true` and `disableActionMap` is `false`, disables the individual InputAction, including for other wrappers sharing it.

The forwarding subscription is disposed before the underlying action is disabled. Cancellation caused by that disabling therefore does not invoke this component's `_onEventTriggered` UnityEvent, even when `_eventTypeUsed` is `canceled`.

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
