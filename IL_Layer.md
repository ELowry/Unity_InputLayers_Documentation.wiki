**Namespace:** `Lowry.UI.InputLayers`

```csharp
public sealed class IL_Layer : IComparable<IL_Layer>, IEquatable<IL_Layer>
```

> An individual input layer configured in an [IL_PriorityLayer](IL_PriorityLayer).[\_layers](IL_PriorityLayer#_layers) list and added to its [\_activeLayers](IL_PriorityLayer#_activelayers) stack when activated.

## 💡General Information

This class represents the core element of the InputLayers system, Layers. Layers are stored and organized within the [IL_ScriptableRefs](IL_ScriptableRefs) singleton scriptable object.

Only the top layer in the highest-priority non-empty activation stack is selected as active. Within a priority, the last layer to have been [Activate](#activate)d takes priority. Inputs or systems that rely on a specific layer should check [\_isActive](#_isactive), which also excludes the activation frame.

This uses a "stack" system so that as layers are [Deactivate](#deactivate)d, previously activated layers become active again.

> **Example:**  
> In your UI, if a popup appears and activates a new layer when it does; all the character controls (registered to a lower layer using a [LayeredAction](LayeredAction)) will stop responding, whereas the popup's buttons will.  
> However, when the popup is closed, its layer will be deactivated, and the layer handling character controls will take back priority.

Each layer is unique and must have a unique [name](#name). This value is used to reference and store the layer.

> _**Note:** Layers are stored inside [IL_PriorityLayer](IL_PriorityLayer)s, which can cause more recently active layers to not take priority when [Activate](#activate)d._

## 📄Fields

### \_frameActivated

```csharp
private int _frameActivated;
```

> Stores the [Time.frameCount🔗](https://docs.unity3d.com/ScriptReference/Time-frameCount.html) to ensure that the layer is not used on the same frame as it was activated on.

### \_name

```csharp
private string _name;
```

> The layer's name  
> **This must be unique!**
>
> > Publicly accessible through [name](#name).

## 📄Properties

### \_priority

```csharp
public int? _priority { get {...} }
```

> The cached zero-based index of this layer's priority within [IL_ScriptableRefs](IL_ScriptableRefs).[r_priorities](IL_ScriptableRefs#r_priorities), or `null` if no cached entry exists.

### \_isActive

```csharp
public bool _isActive { get {...} }
```

> `true` if this layer is currently active.  
> **Security:** will return `false` on the same frame as the layer was activated on.  
> Otherwise, an input could be used to activate a layer, and then be triggered on that same layer immediately.

### \_isActiveUnsafe

```csharp
public bool _isActiveUnsafe { get {...} }
```

> `true` when this layer is currently the unique active layer, even when called on the same frame the layer was activated on.

### \_notActivatedThisFrame

```csharp
internal bool _notActivatedThisFrame { get {...} }
```

> **Security:** Ensures that the layer is not considered active on the same frame as it was activated on.  
Otherwise, an input could be used to activate a layer, and then be triggered on that same layer immediately.

### name

```csharp
public string name { get {...} set {...} }
```

> The layer's name  
> **This must be unique!**

The setter assigns the name directly; it does not enforce uniqueness or rebuild the [lookup caches](IL_ScriptableRefs#getlayerbynamestring).

## 📄Delegates

### onActivated

```csharp
public event Action onActivated;
```

> Invoked by [Activated()](#activated) when the manager selects this layer as active, including when it restores a stacked layer. Merely adding a layer beneath a higher priority does not invoke it, nor does activating the already-selected layer again.

### onDeactivated

```csharp
public event Action onDeactivated;
```

> Invoked by [Deactivated()](#deactivated) when this layer stops being selected, including when the last selected layer is removed without a fallback. Removing a waiting layer from a stack does not invoke it.

## 📄Methods

### Activate()

```csharp
public bool? Activate () {...}
```

> Tries to activate this layer.
>
> **_Returns:_**
>
> - _`true` when the layer has been activated (or was already active)._
> - _`false` when the layer has not been activated (it will still be added to the relevant stack)._
> - _`null` when the layer has no entry in the [priority cache](IL_ScriptableRefs#getpriorityil_layer)._

### Deactivate()

```csharp
public void Deactivate () {...}
```

> Removes this layer from its activation stack if present. If it was selected, the manager first restores the next layer in the same stack, then searches lower priorities if that stack is empty. If no fallback exists, the selected layer and priority become `null`. Removing an absent or waiting layer leaves selection unchanged and does not invoke activation or deactivation events.

### Activated()

```csharp
internal void Activated () {...}
```

> Records the current frame and invokes [onActivated](#onactivated). Called internally when the manager selects the layer.

### Deactivated()

```csharp
internal void Deactivated () {...}
```

> Invokes [onDeactivated](#ondeactivated). Called internally for the previously selected layer when selection changes, including when no layer replaces it.

## 📒Notes

All the `IComparable` and `IEquatable` implementations are built by comparing [\_name](#_name) values, as each layer has a unique name, which is its primary identifier.

Activating the already-selected layer does not repeat `onActivated` or reset its activation frame. When selection changes, the new layer receives `onActivated` before the previous layer receives `onDeactivated`; bindable change notifications follow. Both selected values and their bindable caches have already been updated when handlers run.

Transition handlers must not throw or synchronously activate/deactivate layers. See [transition callbacks](IL_ScriptableRefs#transition-callbacks) for the full notification sequence and callback requirements.
