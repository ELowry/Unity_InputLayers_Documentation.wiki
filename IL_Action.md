**Namespace:** `Lowry.UI.InputLayers`

```csharp
public struct IL_Action
```

> Used to reference an [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) from the [IL_ScriptableRefs](IL_ScriptableRefs).[r_actionsAssets](IL_ScriptableRefs#r_actionsassets) (of type [InputActionAsset🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionAsset.html)) using a custom inspector.

## 💡General Information

This structure is mainly for internal use, and it is unlikely that you will need to work with it directly.

Its main goal is to expose a custom property drawer for the Unity Inspector that can point to any [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) you have configured within an [InputActionAsset🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionAsset.html) registered in the "Actions Assets" parameter field of the InputLayers editor window.

This is a core component of the [LayeredAction](LayeredAction) system.

## 📄Fields

### mapId

```csharp
public string mapId;
```

> Stores the string ID (GUID) of the target [actionId](#actionId).

### actionId

```csharp
public string actionId;
```

> tores the string ID (GUID) of the target [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction).

## 📄Properties

### map

```csharp
internal InputActionMap map { get {...} }
```

> The [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) this [action](#action) belongs to.

### action

```csharp
internal InputAction action { get {...} }
```

> The [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) this struct represents.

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

> Enables the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) this struct represents.

### Disable()

```csharp
internal void Disable () {...}
```

> Disables the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) this struct represents.

### GetActionMap()

```csharp
private InputActionMap GetActionMap () {...}
```

> For use in the [map](#map) getter.
>
> _**Returns:** The [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) this [action](#action) belongs to._
