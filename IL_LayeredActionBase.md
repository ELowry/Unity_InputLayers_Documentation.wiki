**Namespace:** `Lowry.UI.InputLayers`

```csharp
public abstract class IL_LayeredActionBase<T> : MonoBehaviour where T : LayeredAction
```

> **For use in the Inspector only.**  
> A common abstract base class for all implementations of [LayeredAction](LayeredAction) for inspector-based use.

## 💡General Information

This abstract class contains the core logic for exposing [LayeredAction](LayeredAction) derived classes to the Unity Inspector.

By inheriting from this class, you can create custom components that manage different subsets of a `LayeredAction`, allowing them to be automatically enabled/disabled and having their associated [IL_Layer](IL_Layer) activated/deactivated during Unity's lifecycle events (like `Start` and `OnDestroy`).

If you are just looking to use a standard action, you should use the [IL_LayeredAction](IL_LayeredAction) component.

## 📄Properties

### \_\_layeredAction

```csharp
protected abstract T __layeredAction { get; }
```

> Defines the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputAction.html) that will trigger the events if the correct [IL_Layer](IL_Layer) is active.  
> Must be implemented by derived classes to provide the specific `LayeredAction` instance.

## 📄Fields

### \_enableOnStart

```csharp
private bool _enableOnStart = true;
```

> If `true`, the [LayeredAction](LayeredAction) provided by [\_\_layeredAction](#__layeredaction) will remain enabled when the object is loaded.

### \_enableActionMapOnStart

```csharp
private bool _enableActionMapOnStart = true;
```

> If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) associated with [\_\_layeredAction](#__layeredaction) will be enabled when the object is loaded.

### \_enableInputActionOnStart

```csharp
private bool _enableInputActionOnStart = true;
```

> If `true`, the `InputAction` part of the [\_\_layeredAction](#__layeredaction) will be enabled when the object is loaded.

### \_disableOnDestroy

```csharp
protected bool _disableOnDestroy = true;
```

> If `true`, the [LayeredAction](LayeredAction) will be disabled when the object is destroyed.

### \_disableActionMapOnDestroy

```csharp
protected bool _disableActionMapOnDestroy = false;
```

> If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) associated with the [\_\_layeredAction](#__layeredaction) will be disabled when the object is destroyed.

### \_disableInputActionOnDestroy

```csharp
protected bool _disableInputActionOnDestroy = false;
```

> If `true`, the `InputAction` part of the [\_\_layeredAction](#__layeredaction) will be disabled when the object is destroyed.

### \_activateLayerOnStart

```csharp
private bool _activateLayerOnStart = true;
```

> If `true`, the [IL_Layer](IL_Layer) associated with [\_\_layeredAction](#__layeredaction) will be activated when the object is loaded.

### \_deactivateLayerOnDestroy

```csharp
protected bool _deactivateLayerOnDestroy = true;
```

> If `true`, the [IL_Layer](IL_Layer) associated with [\_\_layeredAction](#__layeredaction) will be deactivated when the object is destroyed.

## 📄Methods

### Enable()

```csharp
public void Enable ()
```

> Calls [EnableWithParameters()](#enablewithparametersbool-bool) with default values of `enableActionMap = true` and `enableInputAction = true`.

### EnableWithParameters(bool, bool)

```csharp
public abstract void EnableWithParameters (bool enableActionMap, bool enableInputAction)
```

> Enables this script's [LayeredAction](LayeredAction) and registers its events.  
> Inheriting classes must provide the specific implementation details for their registered actions.

### Disable()

```csharp
public void Disable ()
```

> Calls [DisableWithParameters()](#disablewithparametersbool-bool) with default values of `disableActionMap = false` and `disableInputAction = false`.

### DisableWithParameters(bool, bool)

```csharp
public abstract void DisableWithParameters (bool disableActionMap, bool disableInputAction)
```

> Disables this script's [LayeredAction](LayeredAction) and unregisters its events.  
> Inheriting classes must provide the specific implementation details for their registered actions.

### DisableActionMap()

```csharp
public void DisableActionMap ()
```

> Disables the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) that [\_\_layeredAction](#__layeredaction) belongs to.

### ActivateLayer()

```csharp
public void ActivateLayer ()
```

> Activates the [IL_Layer](IL_Layer) that [\_\_layeredAction](#__layeredaction) belongs to.

### DeactivateLayer()

```csharp
public void DeactivateLayer ()
```

> Deactivates the [IL_Layer](IL_Layer) that [\_\_layeredAction](#__layeredaction) belongs to.
