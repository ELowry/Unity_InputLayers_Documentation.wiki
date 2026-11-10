**Namespace:** `Lowry.UI.InputLayers`

```csharp
[Serializable]
public abstract class LayeredActionStateful<TValue> : LayeredAction where TValue : struct
```

> Extends the [LayeredAction](LayeredAction) class to provide continuous update tracking for value-based inputs.

## 💡General Information

An abstract base class for stateful [LayeredAction](LayeredAction)s.

It polls the action's value in selected update loops and sends samples through [BindableAction](BindableAction) instances (`onValueUpdated`, `onValueUpdatedFixed`, and `onValueUpdatedLate`). Input is read only when the action exists, is enabled, and its corresponding [IL_Layer](IL_Layer) passes its `_isActive` check. That check excludes the frame in which the layer was activated. Otherwise, the sample is `default(TValue)`.

It receives tick events from the Unity game loop through [IL_InputLayersRuntimeManager](IL_InputLayersRuntimeManager). A held non-default value notifies subscribers on every selected tick. Each loop independently sends one default sample after its cached non-default value, then skips unchanged default samples.

### Usage

Declare a concrete implementation as a [serialized field🔗](https://docs.unity3d.com/ScriptReference/SerializeField.html) within your own script to expose its configuration in the Unity Inspector. Implementations include [LayeredAction_Float](LayeredAction_Float), [LayeredAction_Vector2](LayeredAction_Vector2), and [LayeredAction_Vector3](LayeredAction_Vector3); this abstract class cannot be instantiated directly.

Configure the action, layer, and update mode in the Inspector, then subscribe to its [delegates](#delegates) and call `Enable`. A missing action produces default samples; an assigned action must support `ReadValue<TValue>()`. An incompatible control value type is a configuration error. Activate the configured layer separately: `Enable` does not activate it.

```csharp
using System;
using Lowry.UI.InputLayers;
using UnityEngine;

public sealed class AxisListener : MonoBehaviour
{
    [SerializeField] private LayeredAction_Float _axis;
    private IDisposable _subscription;

    private void OnEnable()
    {
        _subscription = _axis.onValueUpdated.Subscribe(OnAxisUpdated, false);
        _axis.Enable(enableMap: true);
    }

    private void OnDisable()
    {
        _subscription?.Dispose();
        _subscription = null;
        _axis.Disable(disableMap: true);
    }

    private void OnAxisUpdated(float value)
    {
        // Cache the value here; use it in your own update loop if needed.
    }
}
```

`Subscribe(..., false)` suppresses the immediate callback with the BindableAction's cached value. Without `false`, subscription invokes the callback immediately, even if the layer is inactive. The example requests map cleanup; the map is disabled when its last registration is removed. See [Disable](#disablebool-bool).

### Polling behavior

- `_updateMode` defaults to `Update`. Only selected loops are subscribed when `Enable` is called.
- Each selected tick reads the action only if it exists, is enabled, and the layer passes `_isActive`; otherwise the current sample is `default(TValue)`.
- If either the current sample or that loop's cached BindableAction value is non-default, polling calls `BindableAction.Invoke(current)`. This stores the sample and notifies subscribers even when it equals the previous value.
- Held non-default input notifies on every selected tick. Release, layer deactivation, or disabling the underlying InputAction produces one default notification per loop that previously cached a non-default value. Unchanged default samples are skipped.
- Each loop uses its own BindableAction cache; there is no shared last-value filter.
- `Enable` first detaches prior polling handlers and silently resets all three cached values. `Disable` detaches all polling handlers and silently resets all three values using `SetValueWithoutNotify(default)`. Neither reset sends callbacks.
- `_updateMode` is applied by `Enable`. Changing it while enabled does not change the active subscriptions; re-enable to apply new flags. `Disable` removes all handlers regardless of the current flags.
- If the runtime manager is destroyed and replaced, re-enable this action to subscribe to the replacement. Subscriptions do not transfer automatically.

## 📄Enums

### UpdateMode

```csharp
[Flags]
public enum UpdateMode
{
	Update = 1 << 0,
	FixedUpdate = 1 << 1,
	LateUpdate = 1 << 2
}
```

> Flags selecting which Unity update loops poll the action and invoke their corresponding BindableAction events. Combine flags to select multiple loops, each with independent cached-value tracking.

## 📄Fields

### \_updateMode

```csharp
private UpdateMode _updateMode = UpdateMode.Update;
```

> Serialized selection of update loops, applied by `Enable`. Re-enable after changing the selection. There is no public setter.

### \_runtimeManager

```csharp
private IL_InputLayersRuntimeManager _runtimeManager;
```

> Stores the runtime manager used for polling subscriptions so all handlers can be detached from that same manager during disable or re-enable, without looking up or creating another instance.

_(See [LayeredAction](LayeredAction#fields) for the extensive list of inherited inspector configuration fields)._

## 📄Delegates

### onValueUpdated

```csharp
public readonly BindableAction<TValue> onValueUpdated = new();
```

> Receives samples from `Update` when that mode is selected. Notifies on every non-default sample and once on return to default, using its own cached value.

### onValueUpdatedFixed

```csharp
public readonly BindableAction<TValue> onValueUpdatedFixed = new();
```

> Receives samples from `FixedUpdate` when that mode is selected. Notifies on every non-default sample and once on return to default, using its own cached value.

### onValueUpdatedLate

```csharp
public readonly BindableAction<TValue> onValueUpdatedLate = new();
```

> Receives samples from `LateUpdate` when that mode is selected. Notifies on every non-default sample and once on return to default, using its own cached value.

_(See [LayeredAction](LayeredAction#delegates) for the inherited standard `BindableAction` events)._

## 📄Methods

### Enable(bool, bool)

```csharp
public override void Enable (bool enableMap = false, bool enableAction = false)
```

> Detaches all polling handlers from the previously cached runtime manager and silently resets all three cached values, then calls `base.Enable(enableMap, enableAction)` to register the standard action handlers and optionally enable the action or map. With both flags `false`, it still registers handlers and polling; the InputAction must already be enabled to supply non-default input.
>
> Caches [IL_InputLayersRuntimeManager](IL_InputLayersRuntimeManager) and attaches only the selected loops' polling handlers. The manager getter creates or recreates an instance when needed unless the application is quitting. Repeated enable calls do not accumulate polling subscriptions. If the manager is unavailable, no polling handlers are attached.
>
> **Parameters:**
>
> - **enableMap**: If `true`, registers this action with its [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) and enables all actions in that map on a new registration. Actions enabled without this flag are not added to the map-registration list.
> - **enableAction**: If `true`, enables the individual action if needed, but only when `enableMap` is `false`. The map branch takes precedence when both flags are `true`.

### Disable(bool, bool)

```csharp
public override void Disable (bool disableMap = false, bool disableAction = false)
```

> First detaches all polling handlers and silently resets the three cached values, then calls `base.Disable(disableMap, disableAction)` once to unregister standard action handlers and optionally disable the map or action.
>
> Cleanup uses the stored manager reference regardless of the current update-mode flags, then clears that reference without creating a manager. With both flags `false`, map registration and the underlying action/map state are left intact.
>
> **Parameters:**
>
> - **disableMap**: If `true`, removes this action's map registration through `IL_ScriptableRefs.RemoveMap`. The map is disabled only when its last registration is removed.
> - **disableAction**: If `true`, disables the individual action if needed, but only when `disableMap` is `false`. When both flags are `true`, only the map-removal path runs.

The cache reset does not send value-update callbacks. Disabling the underlying input may still invoke the inherited `onCanceledEvent` synchronously before its handlers are removed. Do not call `Enable()` from that cancellation callback; defer it until `Disable()` returns. See [LayeredAction.Disable](LayeredAction#disablebool-bool).

### InvokeUpdate(BindableAction<TValue>)

```csharp
private void InvokeUpdate (BindableAction<TValue> bindableAction)
```

> Uses `_inputAction.ReadValue<TValue>()` only when the action exists, is enabled, and the layer passes `_isActive`; otherwise uses `default(TValue)`. If either this sample or `bindableAction.value` is non-default, calls `bindableAction.Invoke(current)` to store the sample and notify subscribers. If both are default, skips notification. Each loop therefore handles its own return to default independently.
