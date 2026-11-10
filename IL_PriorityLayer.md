**Namespace:** `Lowry.UI.InputLayers`

```csharp
public sealed class IL_PriorityLayer
```

> Used in [IL_ScriptableRefs](IL_ScriptableRefs).[r_priorities](IL_ScriptableRefs#r_priorities) to separate layers by priority. Higher priorities (later in the list) take precedence while their [\_activeLayers](#_activelayers) stack is non-empty.

## 💡General Information

This class is used to handle InputLayer **priorities**.

Priorities represent a group of [IL_Layer](IL_Layer)s whose stacked layers take precedence over layers in a lower priority, regardless of which layer was last activated.

Layers are configured in a priority's [\_layers](#_layers) list. Activation uses the [cached, name-based priority lookup](IL_ScriptableRefs#getpriorityil_layer), not a fresh search of that list.

This class exposes a custom property drawer for the Unity Inspector that is used for the InputLayers editor window.

## 📄Fields

### \_name

```csharp
public string _name;
```

> Used for display in the [IL_ScriptableRefs](IL_ScriptableRefs).[r_priorities](IL_ScriptableRefs#r_priorities) inspector. Editor storage refreshes set this to `"Priority {index}"`.

### \_layers

```csharp
public List<IL_Layer> _layers;
```

> The layers contained within this priority.

### \_activeLayers

```csharp
public readonly StackableList<IL_Layer> _activeLayers;
```

> The activation stack for this priority, ordered by activation. After activation or deactivation, the manager scans priorities from highest to lowest and selects the top layer of the first non-empty stack; the other entries remain queued. If all stacks are empty, the selected layer and current priority are `null`. Removing a waiting entry does not invoke activation or deactivation events.

## 📄Properties

### \_hasActiveLayers

```csharp
public bool _hasActiveLayers => _activeLayers.Count > 0;
```

> _**Returns:** `true` unless [\_activeLayers](#_activelayers) is empty._
