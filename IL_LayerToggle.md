**Namespace:** `Lowry.UI.InputLayers`

```csharp
public sealed class IL_LayerToggle : MonoBehaviour
```

> **Designed for Inspector-based use.**  
> Allows the use of [InputLayer](InputLayer)s in the Unity inspector.

## 💡General Information

This script is designed to expose an [InputLayer](InputLayer) in the Unity Inspector.

It lets you [Activate()](#activate) or [Deactivate()](#deactivate) the layer either on `Start()` or `OnDestroy()`, or manually using [UnityEvents🔗](https://docs.unity3d.com/Manual/UnityEvents.html).

Along with the [IL_LayeredAction](IL_LayeredAction) script, it lets you make full use of InputLayers directly from within the Unity Editor interface.

It does not react to `OnEnable()` or `OnDisable()`. Hiding or disabling a GameObject does not automatically deactivate its layer; call `Deactivate()` when that is the intended behavior.

## 📄Fields

### \_layer

```csharp
private InputLayer _layer;
```

> The [IL_Layer](IL_Layer) that will be controllable through the inspector.

### \_activateOnStart

```csharp
private bool _activateOnStart = true;
```

> If `true`, the [\_layer](#_layer) will be activated when the object is loaded (`Start()`).

### \_deactivateOnDestroy

```csharp
private bool _deactivateOnDestroy = true;
```

> If `true`, the [\_layer](#_layer) will be deactivated when the object is destroyed (`OnDestroy()`).

## 📄Methods

### Activate()

```csharp
public void Activate ()
```

> Tries to activate the [\_layer](#_layer).
>
> _Note: The layer will only become active if there are no active layers at a higher [IL_PriorityLayer](IL_PriorityLayer) within the [IL_ScriptableRefs](IL_ScriptableRefs).[r_priorities](IL_ScriptableRefs#r_priorities) list._

### Deactivate()

```csharp
public void Deactivate ()
```

> Deactivates the [\_layer](#_layer).
