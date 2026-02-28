**Namespace:** `Lowry.UI.InputLayers`

```csharp
public sealed class IL_ScriptableRefs : SingletonScriptableObject<IL_ScriptableRefs>
```

> The main [ScriptableObject🔗](https://docs.unity3d.com/Manual/class-ScriptableObject.html) used as a "singleton" static storage for input layers as a list of [priorities](#r_priorities).

## 💡General Information

This class serves three main functions:

1. Storing user configuration for InputLayers as described [here](/ELowry/Unity_InputLayers_Documentation/wiki#-configuration).
2. Handling the core processes used to assign, sort and validate layers.
3. Triggering the events that allow other scripts to react to layer changes.

You will need to reference this script whenever you wish to interact directly with the hierarchy of [priorities](#r_priorities) and [layers](IL_layer#_layers), or have code react to layer [activation](#activatelayeril_layer)/[deactivation](#deactivatelayeril_layer) events.

> **Note:** It is built using a `SignletonScriptableObject` structure; meaning that any property starting with `r_` can be accessed directly (ex: `IL_ScriptableRefs.r_activeLayer`), while any method or a public property without the prefix will need to be called using the Instance reference (ex: `IL_ScriptableRefs.Instance.GetLayerByName("Base")`).*  
> *This also means that only one copy of this script can exist in your project hierarchy. However, its creation is handled automatically; so you should not have to interact with it directly.*

ℹ️ *As this script is quite extensive, this documentation page only covers properties and methods that are deemed relevant to InputLayers users.*

## 📄Properties

### r_actionsAssets

```csharp
public static List<InputActionAsset> r_actionsAssets { get {...} set {...} }
```

> The current [InputActionAsset](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionAsset.html) file used to define all inputs.

### r_priorities

```csharp
public static List<IL_PriorityLayer> r_priorities { get {...} }
```

> The main list of [IL_Layer](IL_Layer)s split into [IL_PriorityLayer](IL_PriorityLayer)s (aka. priorities).

### r_activeLayer

```csharp
public static IL_Layer r_activeLayer { get {...} }
```

> The currently active layer.  
> Only one layer can be active at a time.  
> All others will be "stacked under" it, waiting to be restored when they "resurface" to the top.

### r_activePriorityLayer

```csharp
public static IL_PriorityLayer r_activePriorityLayer { get {...} }
```

> The current priority layer.  
> It represents the _last_ item in [r_priorities](#r_priorities) with an active layer.

### r_actionMaps

```csharp
public static PseudoSerializableDictionary<InputActionMap, List<LayeredAction>> r_actionMaps { get {...} set {...} }
```

> Holds all <see cref="LayeredAction"/>s referenced by the [InputActionMap](InputActionMap) they have enabled (see [LayeredAction](LayeredAction).[Enable()](LayeredAction#enable)).  
> All maps with actions assigned to them are activated; all others are deactivated.

## 📄Delegates

### r_onActiveLayerChanged

```csharp
public static Action<IL_Layer> r_onActiveLayerChanged { get {...} set {...} }
```

> Is called when the [r_activeLayer](#r_activeLayer) is changed.  
> It will be `null` if no layer is active.

### r_onCurrentPriorityLayerChanged

```csharp
public static Action<int?> r_onCurrentPriorityLayerChanged { get {...} set {...} }
```

> Is called when the [r_activePriorityLayer](#r_activePriorityLayer) is changed.  
> It will be `null` if no layer is active.
>
> If not `null`, this `int` corresponds to an id within the [r_priorities](#r_priorities) list.

## 📄Methods

### AddMap(InputActionMap, LayeredAction)

```csharp
public void AddMap (InputActionMap map, LayeredAction action) {...}
```

> Adds a map/action reference in <see cref="_actionMaps"/>.  
> As long as the [LayeredAction](LayeredAction) remains in the list, the reference map will remain enabled.
>
> **_Parameters:_**
>
> - **map**: The [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) to keep enabled while the action is registered.
> - **action**: The action to register for a given map.

### RemoveMap(InputActionMap, LayeredAction)

```csharp
public void RemoveMap (InputActionMap map, LayeredAction action) {...}
```

> Removes a map/action reference in <see cref="_actionMaps"/>.  
> The reference map will only be disabled if this is the last [LayeredAction](LayeredAction) assigned to it.
>
> **_Parameters:_**
>
> - **map**: The [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) to no longer keep enabled for the sake of this action.
> - **action**: The action to unregister for a given map.

### GetLayerByName(string)

```csharp
public IL_Layer GetLayerByName (string name) {...}
```

> Get a layer object based on its name.
>
> **_Parameters:_**
>
> - **name**: The name of the target layer.
>
> _**Returns:** The unique [IL_Layer](IL_Layer) object which has the provided name._

### GetPriority(IL_Layer)

```csharp
public int? GetPriority (IL_Layer layer_) {...}
```

> Gets a given layer's priority level.
>
> _**Returns:** `null` if the layer is not included in the [r_priorities](#r_priorities) list._

## 📄Internal Methods

> These are included here to help with overall comprehension of how InputLayers works; but will are not directly useful for your projects.

### ActivateLayer(IL_Layer)

```csharp
internal bool? ActivateLayer (IL_Layer layer_) {...}
```

> Tries to activate a layer.
>
> _**Note:** This method is called when using [IL_Layer](IL_Layer).[Activate()](IL_Layer#activate)._
>
> **_Parameters:_**
>
> - **layer\_**: The layer which should be activated.
>
> **_Returns:_**
>
> - _`true` when the layer has been activated (or was already active)._
> - _`false` when the layer has not been activated (it will still be added to the relevant stack)._
> - _`null` when the layer isn't present inside any of the [r_priorities](#r_priorities)._

### DeactivateLayer(IL_Layer)

```csharp
internal void DeactivateLayer (IL_Layer layer_) {...}
```

> Deactivates a layer.
>
> _**Note:** This method is called when using [IL_Layer](IL_Layer).[Deactivate()](IL_Layer#deactivate)._
>
> **_Parameters:_**
>
> - **layer\_**: The layer which should be deactivated.
