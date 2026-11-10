**Namespace:** `Lowry.UI.InputLayers`

```csharp
public abstract class IL_LayeredActionStateful<TAction, TValue> : IL_LayeredActionBase<TAction>
	where TAction : LayeredActionStateful<TValue>
	where TValue : struct
```

> Extends the [IL_LayeredActionBase](IL_LayeredActionBase) class to forward stateful value updates to a UnityEvent.

> **For use in the Inspector only.**  
> An abstract base class for allowing the use of [LayeredActionStateful<TValue>](LayeredActionStateful) in the Unity inspector.

## 💡General Information

This abstract class contains the core logic for exposing [LayeredActionStateful<TValue>](LayeredActionStateful) derived classes to the Unity Inspector.

Derived components forward value updates from the selected Unity update loops (`Update`, `FixedUpdate`, and `LateUpdate`) to one `UnityEvent<TValue>`. Non-default input requires an enabled action and a configured layer that passes its `_isActive` check, which excludes its activation frame. Otherwise, polling uses a default sample.

The underlying [LayeredActionStateful<TValue>](LayeredActionStateful) polls through [IL_InputLayersRuntimeManager](IL_InputLayersRuntimeManager). Its [BindableAction](BindableAction) events notify on every selected tick while a non-default value is held, and independently send one default notification per loop on release, layer deactivation, or action disabling. Unchanged default samples are skipped. See [polling behavior](LayeredActionStateful#polling-behavior).

### Usage

Use a concrete component such as [IL_LayeredAction_Float](IL_LayeredAction_Float), [IL_LayeredAction_Vector2](IL_LayeredAction_Vector2), or [IL_LayeredAction_Vector3](IL_LayeredAction_Vector3). Configure its action, layer, update mode, and value-updated UnityEvent in the Inspector.

The inherited defaults activate the layer in `Awake` and call `EnableWithParameters(true, true)` in `Start`. `Enable()` and `Disable()` call these parameterized methods with `(true, true)` and `(false, false)`, respectively. There is no automatic forwarding from Unity's `OnEnable` or `OnDisable`; disabling the component or GameObject does not call `Disable()`.

## 📄Properties

### \_\_layeredAction

```csharp
protected abstract TAction __layeredAction { get; }
```

> Inherited abstract property declared by [IL_LayeredActionBase](IL_LayeredActionBase). This class does not redeclare or override it; concrete components implement it to return their stateful action.

### \_\_onValueUpdatedEvent

```csharp
protected abstract UnityEvent<TValue> __onValueUpdatedEvent { get; }
```

> Supplies the `UnityEvent<TValue>` invoked by `OnValueUpdatedHandler`. Derived classes must implement it. Layer filtering occurs in the underlying action's polling method, not in this property or the forwarding handler.

## 📄Fields

### \_updateSubscription

```csharp
private IDisposable _updateSubscription;
```

> Tracks the subscription to `__layeredAction.onValueUpdated`.

### \_fixedUpdateSubscription

```csharp
private IDisposable _fixedUpdateSubscription;
```

> Tracks the subscription to `__layeredAction.onValueUpdatedFixed`.

### \_lateUpdateSubscription

```csharp
private IDisposable _lateUpdateSubscription;
```

> Tracks the subscription to `__layeredAction.onValueUpdatedLate`.

*(See [IL_LayeredActionBase](IL_LayeredActionBase#fields) for the extensive list of inherited inspector configuration fields).*

## 📄Methods

*(See [IL_LayeredActionBase](IL_LayeredActionBase#methods) for the documentation of inherited lifecycle methods, including `Enable()`, `Disable()`, `ActivateLayer()`, `DisableActionMap()` and more).*

### EnableWithParameters(bool, bool)

```csharp
public override void EnableWithParameters (bool enableActionMap, bool enableInputAction)
```

> Returns if `__layeredAction` is null. Otherwise, disposes the previous subscriptions, subscribes to all three stateful [BindableAction](BindableAction) events (`onValueUpdated`, `onValueUpdatedFixed`, and `onValueUpdatedLate`) without an immediate callback, then calls `__layeredAction.Enable(enableActionMap, enableInputAction)`. The underlying action silently resets cached values and applies its update-mode selection on enable. Re-enable to apply changed update-mode flags.
>
> **Parameters:**
>
> - **enableActionMap**: If `true`, registers this action with its [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) and enables all actions in the map on a new registration.
> - **enableInputAction**: If `true`, enables the individual action if needed, but only when `enableActionMap` is `false`. The map branch takes precedence when both flags are `true`.

### DisableWithParameters(bool, bool)

```csharp
public override void DisableWithParameters (bool disableActionMap, bool disableInputAction)
```

> Returns if `__layeredAction` is null. Otherwise, disposes and clears the three forwarding subscriptions, then calls `__layeredAction.Disable(disableActionMap, disableInputAction)`. All polling handlers are detached from the stored manager regardless of the current update-mode flags, and cached values are reset silently. It does not invoke the UnityEvent with a default value. With both flags `false`, map registration and the underlying action/map state remain intact.
>
> **Parameters:**
>
> - **disableActionMap**: If `true`, removes this action's map registration. The map is disabled only when its last registration is removed.
> - **disableInputAction**: If `true`, disables the individual action if needed, but only when `disableActionMap` is `false`. When both flags are `true`, only the map-removal path runs.

### OnDestroy()

```csharp
private void OnDestroy ()
```

> Calls `DisableWithParameters(_disableActionMapOnDestroy, _disableInputActionOnDestroy)` whenever `_disableOnDestroy` is `true`, without checking whether a runtime manager instance exists. Cleanup uses the action's stored manager reference and does not create a manager. Independently calls `DeactivateLayer()` if `_deactivateLayerOnDestroy` is `true`.

### OnValueUpdatedHandler(TValue)

```csharp
private void OnValueUpdatedHandler (TValue value)
```

> Receives notifications from all three stateful events and invokes [\_\_onValueUpdatedEvent](#__onvalueupdatedevent) with the supplied value if the UnityEvent is not null. It does not check the layer again.
