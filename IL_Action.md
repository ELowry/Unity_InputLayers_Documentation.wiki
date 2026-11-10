**Namespace:** `Lowry.UI.InputLayers`

```csharp
public struct IL_Action
```

> Used to reference an [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) from the [InputActionAsset🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionAsset.html) files registered in [IL_ScriptableRefs](IL_ScriptableRefs).[r_actionsAssets](IL_ScriptableRefs#r_actionsassets) using a custom inspector.

## 💡General Information

This structure is mainly for internal use, and it is unlikely that you will need to work with it directly.

Its main goal is to expose a custom property drawer for the Unity Inspector that can point to any [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) you have configured within an [InputActionAsset🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionAsset.html) registered in the "Actions Assets" parameter field of the InputLayers editor window.

This is a core component of the [LayeredAction](LayeredAction) system.

The action and map accessors are `internal`. Successful lookups are cached in this struct; changing [mapId](#mapid), [actionId](#actionid), or the registered assets does not clear those cached references. Failed lookups are retried on later access.

## 📄Fields

### mapId

```csharp
public string mapId;
```

> Stores the string ID (GUID) of the target [InputActionMap](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html).

### actionId

```csharp
public string actionId;
```

> Stores the string ID (GUID) of the target [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction).

## 📄Properties

### map

```csharp
internal InputActionMap map { get {...} }
```

> The [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) matching [mapId](#mapid), found across the registered assets and cached on first success. Returns `null` if the ID is empty or no match exists.

### action

```csharp
internal InputAction action { get {...} }
```

> The [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) matching [actionId](#actionid) within [map](#map), cached on first success. Returns `null` if the map cannot be resolved, the ID is empty, or no match exists.

### mapEnabled

```csharp
internal bool mapEnabled { get {...} }
```

> `true` if [map](#map) exists and is enabled; otherwise `false`.

### enabled

```csharp
internal bool enabled { get {...} }
```

> `true` if [action](#action) exists and is enabled; otherwise `false`.

## 📄Methods

### Enable()

```csharp
internal void Enable () {...}
```

> Enables the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) this struct represents.
> Does nothing if the action cannot be resolved.

### Disable()

```csharp
internal void Disable () {...}
```

> Disables the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html?q=InputAction) this struct represents.
> Does nothing if the action cannot be resolved.

### GetActionMap()

```csharp
private readonly InputActionMap GetActionMap () {...}
```

> For use in the [map](#map) getter.
>
> _**Returns:** The first [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputActionMap.html) matching [mapId](#mapid) across [r_actionsAssets](IL_ScriptableRefs#r_actionsassets), skipping null assets, or `null` if none matches or the ID is empty._
