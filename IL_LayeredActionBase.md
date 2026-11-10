**Namespace:** `Lowry.UI.InputLayers`

```csharp
public abstract class IL_LayeredActionBase<T> : MonoBehaviour where T : LayeredAction
```

> **Designed for Inspector-based use.**  
> A common abstract base class for all implementations of [LayeredAction](LayeredAction) for inspector-based use.

## 💡General Information

This abstract class contains the core logic for exposing [LayeredAction](LayeredAction) derived classes to the Unity Inspector.

By inheriting from this class, you can create custom components that manage different subsets of a `LayeredAction`, allowing them to be automatically enabled/disabled and having their associated [IL_Layer](IL_Layer) activated/deactivated during Unity's lifecycle events (like `Start` and `OnDestroy`).

The base class activates the layer in `Awake()` and enables the wrapper in `Start()`, according to the toggles below. Concrete components implement destruction cleanup. There is no automatic `OnEnable()`/`OnDisable()` handling: disabling the component or GameObject is not the same as calling its `Disable()` method.

This base class has two primary branches of implementations for use in the inspector:

- **Discrete Actions:** [`IL_LayeredAction`](IL_LayeredAction) is used for standard, single-fire input actions (e.g., button presses).
- **Stateful (Continuous) Actions:** [`IL_LayeredActionStateful<TAction, TValue>`](IL_LayeredActionStateful) is used for continuous inputs.  
  Available concrete implementations include [`IL_LayeredAction_Float`](IL_LayeredAction_Float), [`IL_LayeredAction_Vector2`](IL_LayeredAction_Vector2), and [`IL_LayeredAction_Vector3`](IL_LayeredAction_Vector3).

## 📄Properties

### \_\_layeredAction

```csharp
protected abstract T __layeredAction { get; }
```

> Supplies the `LayeredAction` instance managed by this component. Derived classes must implement it. The wrapper selects the InputAction and filters it by layer.

## 📄Fields

### \_enableOnStart

```csharp
private bool _enableOnStart = true;
```

> If `true`, enables the [LayeredAction](LayeredAction) provided by [\_\_layeredAction](#__layeredaction) in `Start()`.

### \_enableActionMapOnStart

```csharp
private bool _enableActionMapOnStart = true;
```

> If `true`, enables the associated InputActionMap when `_enableOnStart` runs in `Start()`.

### \_enableInputActionOnStart

```csharp
private bool _enableInputActionOnStart = true;
```

> If `true`, enables the individual InputAction when `_enableOnStart` is `true` and `_enableActionMapOnStart` is `false`. Enabling the map already enables its actions.

### \_disableOnDestroy

```csharp
protected bool _disableOnDestroy = true;
```

> If `true`, the [LayeredAction](LayeredAction) will be disabled when the object is destroyed.

### \_disableActionMapOnDestroy

```csharp
protected bool _disableActionMapOnDestroy = false;
```

> If `true` and `_disableOnDestroy` is `true`, removes the wrapper's map registration on destruction. The map is disabled only when its last registration is removed.

### \_disableInputActionOnDestroy

```csharp
protected bool _disableInputActionOnDestroy = false;
```

> If `true`, disables the individual InputAction on destruction when `_disableOnDestroy` is `true` and `_disableActionMapOnDestroy` is `false`. Other wrappers sharing that InputAction are affected.

### \_activateLayerOnStart

```csharp
private bool _activateLayerOnStart = true;
```

> If `true`, activates the associated [IL_Layer](IL_Layer) in `Awake()`, despite the field's `OnStart` name.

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

> Removes the wrapper's map registration through `LayeredAction.DisableMap()`. The map is disabled only when its last registration is removed.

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
