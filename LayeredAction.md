**Namespace:** `Lowry.UI.InputLayers`

```csharp
public class LayeredAction
```

> Used to represent an [IL_Action](IL_Action) and register its [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html), but filtered to only fire when the desired [InputLayer](InputLayer) ([\_layer](#_layer)) is active.

## 💡General Information

This class is used as a filtering system for Unity's [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) within the context of InputLayers.

The core concept is that events raised by the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) will only be passed onto this script's [delegates](#delegates) if the [\_layer](#_layer) it is registered under is active.

### Usage

Expose this class as a [serialized field🔗](https://docs.unity3d.com/ScriptReference/SerializeField.html) in your own scripts. Its action and layer fields use custom Inspector dropdowns.

This allows you to easily select a specific [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) and the [InputLayer](InputLayer) it should be registered to.

Then, you can simply react to its [delegates](#delegates) in order to perform the desired actions.

These fields are [BindableAction](BindableAction) instances, not C# events. Subscribe with `Subscribe(callback, false)` and dispose the returned token when you no longer need the callback. The `false` prevents an immediate callback with the stored context.

```csharp
using System;
using Lowry.UI.InputLayers;
using UnityEngine;
using UnityEngine.InputSystem;

public class ConfirmInput : MonoBehaviour
{
    [SerializeField] private LayeredAction _confirmAction;
    private IDisposable _subscription;

    private void Start()
    {
        _subscription = _confirmAction.onPerformedEvent.Subscribe(OnConfirm, false);
        _confirmAction._layer.Activate();
        _confirmAction.Enable(enableAction: true);
    }

    private void OnDestroy()
    {
        _subscription?.Dispose();
        _confirmAction.Disable();
        _confirmAction._layer.Deactivate();
    }

    private void OnConfirm(InputAction.CallbackContext context) { }
}
```

This example leaves the underlying InputAction enabled on cleanup because other wrappers may share it. Use `Disable(disableAction: true)` only when you own that action's lifetime. Likewise, activate/deactivate a shared layer in one owner rather than in every listener.

Layer checks use [InputLayer._isActive](InputLayer#_isactive), which rejects input on the frame the layer becomes active. Enabling a wrapper does not activate its layer.

> _**Tip:** In cases where another type of input should trigger the same effect as this [LayeredAction](#) (such as clicking on a button instead of using a controller input to activate it), then you can filter it based on [\_layer](#_layer).[\_isActive](InputLayer#_isactive), or use the [\_layer](#_layer).[onActivated](InputLayer#onactivated) and [\_layer](#_layer).[onDeactivated](InputLayer#ondeactivated) events to know if the action's layer is currently active._

## 📄Fields

### \_action

```csharp
private IL_Action _action;
```

> Used to represent the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) this acts as a filtered pass-through for.

## \_layer

```csharp
public InputLayer _layer;
```

> The [InputLayer](InputLayer) that must be active for these actions to be performed.

## 📄Properties

### \_inputAction

```csharp
public InputAction _inputAction { get {...} }
```

> The [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) this acts as a filtered pass-through for.

`_inputAction` can be `null` if its configured reference cannot be resolved.

### \_name

```csharp
public string _name { get {...} }
```

> The name of the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) this acts as a filtered pass-through for.

Returns `"Missing Action"` if the reference cannot be resolved.

### \_type

```csharp
public InputActionType? _type { get {...} }
```

> The [InputActionType🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionType.html) of the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) this acts as a filtered pass-through for.

Returns `null` if the reference cannot be resolved.

## 📄Delegates

### onPerformedEvent

```csharp
public readonly BindableAction<CallbackContext> onPerformedEvent = new();
```

> Triggered when [\_action](#_action) gets Performed **and** [\_layer](#_layer) is active.

### onStartedEvent

```csharp
public readonly BindableAction<CallbackContext> onStartedEvent = new();
```

> Triggered when [\_action](#_action) gets Started **and** [\_layer](#_layer) is active.

### onCanceledEvent

```csharp
public readonly BindableAction<CallbackContext> onCanceledEvent = new();
```

> Triggered when [\_action](#_action) gets Canceled **and** [\_layer](#_layer) is active.

All three fields store the last `CallbackContext`. Action dispatch uses `BindableAction.Invoke`, which notifies subscribers even when the context equals the stored value.

## 📄Methods

### Enable(bool, bool)

```csharp
public virtual void Enable (bool enableMap = false, bool enableAction = false) {...}
```

> Registers callbacks on the referenced InputAction. With both arguments `false`, it does not enable the InputAction or its map; one must already be enabled elsewhere.
>
> **Parameters:**
>
> - **enableMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be enabled.  
>   This wrapper is registered with `IL_ScriptableRefs.AddMap`, which enables all actions in the map even if some were already enabled individually.
> - **enableAction**: If `true` and `enableMap` is `false`, enables only the referenced InputAction.

### Disable(bool, bool)

```csharp
public virtual void Disable (bool disableMap = false, bool disableAction = false) {...}
```

> Unregisters this wrapper's InputAction callbacks. With both arguments `false`, it leaves the InputAction and map enabled and does not remove a map registration.
>
> **Parameters:**
>
> - **disableMap**: If `true`, unregisters this wrapper's map reference. The map is disabled only when its last registration is removed.
> - **disableAction**: If `true` and `disableMap` is `false`, disables the referenced InputAction. This affects other wrappers sharing that InputAction.

If the call disables the underlying input, cancellation callbacks can run synchronously before this wrapper's InputAction handlers are removed. Avoid calling `Enable()` again from that cancellation callback; schedule re-enabling after `Disable()` returns. With both flags `false`, this method only unregisters handlers and does not disable input.


### EnableMap()

```csharp
internal void EnableMap () {...}
```

> Enables the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to.

### DisableMap()

```csharp
internal void DisableMap () {...}
```

> Tries to disable the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to.

### ActionPerformed(InputAction.CallbackContext)

```csharp
protected virtual void ActionPerformed (InputAction.CallbackContext context) {...}
```

> Must be called as a result of [\_action](#_action) being Performed.

### PerformAction(InputAction.CallbackContext?)

```csharp
public void PerformAction(InputAction.CallbackContext? context = null) {...}
```

> Assigns a context to [onPerformedEvent](#onperformedevent) when [\_layer](#_layer) is active.

This dispatches through `BindableAction.Invoke`; it does not check whether `Enable()` was called. A `null` context becomes a default `CallbackContext`. Repeated parameterless calls notify subscribers each time the layer check passes.
>
> **Parameters:**
>
> - **context**: Should be left as `null` when using this method manually.

### ActionStarted(InputAction.CallbackContext)

```csharp
protected virtual void ActionStarted (InputAction.CallbackContext context) {...}
```

> Must be called as a result of [\_action](#_action) being Started.

### StartAction(InputAction.CallbackContext?)

```csharp
public void StartAction(InputAction.CallbackContext? context = null) {...}
```

> Assigns a context to [onStartedEvent](#onstartedevent) when [\_layer](#_layer) is active.

Like `PerformAction()`, this notifies subscribers whenever the layer check passes, including for equal contexts.
>
> **Parameters:**
>
> - **context**: Should be left as `null` when using this method manually.

### ActionCanceled(InputAction.CallbackContext)

```csharp
protected virtual void ActionCanceled (InputAction.CallbackContext context) {...}
```

> Must be called as a result of [\_action](#_action) being Canceled.

### CancelAction(InputAction.CallbackContext?)

```csharp
public void CancelAction(InputAction.CallbackContext? context = null) {...}
```

> Assigns a context to [onCanceledEvent](#oncanceledevent) when [\_layer](#_layer) is active.

Like `PerformAction()`, this notifies subscribers whenever the layer check passes, including for equal contexts.
>
> **Parameters:**
>
> - **context**: Should be left as `null` when using this method manually.
