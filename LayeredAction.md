**Namespace:** `Lowry.UI.InputLayers`

```csharp
public class LayeredAction
```

> Used to represent an [IL_Action](IL_Action) and register its [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html), but filtered to only fire when the desired [InputLayer](InputLayer) ([\_layer](#_layer)) is active.

## 💡General Information

This class is used as a filtering system for Unity's [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) within the context of InputLayers.

The core concept is that events raised by the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) will only be passed onto this script's [delegates](#delegates) if the [\_layer](#_layer) it is registered under is active.

### Usage

This class is designed to be exposed as a [serialized field🔗](https://docs.unity3d.com/ScriptReference/SerializeField.html) within your own scripts in order to expose its custom property drawer in your Unity Inspector.

This allows you to easily select a specific [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) and the [InputLayer](InputLayer) it should be registered to.

Then, you can simply react to its [delegates](#delegates) in order to perform the desired actions.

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

### \_name

```csharp
public string _name { get {...} }
```

> The name of the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) this acts as a filtered pass-through for.

### \_type

```csharp
public InputActionType? _type { get {...} }
```

> The [InputActionType🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionType.html) of the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) this acts as a filtered pass-through for.

## 📄Delegates

### onPerformedEvent

```csharp
public event Action<CallbackContext> onPerformedEvent;
```

> Triggered when [\_action](#_action) gets Performed **and** [\_layer](#_layer) is active.

### onStartedEvent

```csharp
public event Action<CallbackContext> onStartedEvent;
```

> Triggered when [\_action](#_action) gets Started **and** [\_layer](#_layer) is active.

### onCanceledEvent

```csharp
public event Action<CallbackContext> onCanceledEvent;
```

> Triggered when [\_action](#_action) gets Calceled **and** [\_layer](#_layer) is active.

## 📄Methods

### Enable(bool, bool)

```csharp
public virtual void Enable (bool enableMap = false, bool enableAction = false) {...}
```

> Initializes this action, enabling it and/or the entire map it belongs to.  
> The map will remain enabled as long as <see cref="LayeredAction"/>s that belong to it are enabled.
>
> **Parameters:**
>
> - **enableMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be enabled.  
>   The map will remain enabled as long as [LayeredAction](#)s that belong to it are enabled.
> - **enableAction**: If `true`, the action will be "manually" enabled.

### Disable(bool, bool)

```csharp
public virtual void Disable (bool disableMap = false, bool disableAction = false) {...}
```

> Closes down this action, disabling it and/or the entire map it belongs to.  
> The map will remain enabled as long as [LayeredAction](#)s that belong to it are enabled.
>
> **Parameters:**
>
> - **disableMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be disabled.  
>   The map will remain enabled as long as [LayeredAction](#)s that belong to it are enabled.
> - **disableAction**: If `true`, the action will be "manually" disabled.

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

> Can be called to force the [onPerformedEvent](#onperformedevent) to be triggered as long as [\_layer](#_layer) is active.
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

> Can be called to force the [onStartedEvent](#onstartedevent) to be triggered as long as [\_layer](#_layer) is active.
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

> Can be called to force the [onCanceledEvent](#oncanceledevent) to be triggered as long as [\_layer](#_layer) is active.
>
> **Parameters:**
>
> - **context**: Should be left as `null` when using this method manually.
