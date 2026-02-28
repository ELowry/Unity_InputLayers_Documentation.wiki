**Namespace:** `Lowry.UI.InputLayers`

```csharp
public struct IL_Action
```

> Used to reference an [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) from the [IL_ScriptableRefs](IL_ScriptableRefs).[r_actionsAssets](IL_ScriptableRefs#r_actionsassets) (of type [InputActionAsset🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionAsset.html)) using a custom inspector.

## 💡General Information

This structure is mainly for internal use, and it is unlikely that you will need to work with it directly.

Its main goal is to expose a custom property drawer for the Unity Inspector that can point to any [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) you have configured within an [InputActionAsset🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionAsset.html) registered in the "Actions Assets" parameter field of the InputLayers editor window.

This is a core component of the [LayeredAction](LayeredAction) system.

## 📄Fields

### mapId

```csharp
public int mapId;
```

> Stores the position of the target [actionId](#actionId)'s [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) parent within the [InputActionAsset🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionAsset.html).[actionMaps🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionAsset.html#UnityEngine_InputSystem_InputActionAsset_actionMaps) list.

### actionId

```csharp
public int actionId;
```

> Stores the position of the target [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) within the [map](#map)'s [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html).[actions](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html#UnityEngine_InputSystem_InputActionMap_actions) list.

## 📄Properties

### map

```csharp
internal InputActionMap map { get {...} }
```

> The [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) this [action](#action) belongs to.

### action

```csharp
internal InputAction action { get {...} }
```

> The [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) this struct represents.

### mapEnabled

```csharp
internal bool mapEnabled { get {...} }
```

> `true` if [map](#map) is enabled.

### enabled

```csharp
internal bool enabled { get {...} }
```

> `true` if [action](#action) is enabled.

## 📄Methods

### Enable()

```csharp
internal void Enable () {...}
```

> Enables the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) this struct represents.

### Disable()

```csharp
internal void Disable () {...}
```

> Disables the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) this struct represents.

### GetActionMap()

```csharp
private InputActionMap GetActionMap () {...}
```

> For use in the [map](#map) getter.
>
> _**Returns:** The [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.19/api/UnityEngine.InputSystem.InputActionMap.html) this [action](#action) belongs to._
