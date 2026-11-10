**Namespace:** `Lowry.UI.InputLayers`

```csharp
[DefaultExecutionOrder(-1000)]
public sealed class IL_InputLayersRuntimeManager : MonoBehaviour
```

## 💡General Information

This singleton component connects [stateful actions](LayeredActionStateful) to Unity's update loops. Its `Instance` getter finds an existing manager or creates a hidden `[InputLayers Runtime]` GameObject. `Awake()` marks it `DontDestroyOnLoad`, so it persists between scenes. You do not normally need to add it manually.

## 📄Properties

### Instance

```csharp
public static IL_InputLayersRuntimeManager Instance { get; private set; }
```

Returns the manager, creating it when needed. Returns `null` during application shutdown. Destroying the active manager outside shutdown allows a later access to create a replacement.

Existing stateful actions do not automatically transfer their subscriptions to a replacement manager. Re-enable them explicitly after replacement. Normally, the persistent manager should be left running between scenes.

### HasInstance

```csharp
public static bool HasInstance { get; }
```

Checks whether a manager exists and the application is not shutting down, without creating one. Stateful actions keep their subscribed manager reference for cleanup.

## 📄Events

```csharp
public event Action onUpdate;
public event Action onFixedUpdate;
public event Action onLateUpdate;
```

Invoked from `Update()`, `FixedUpdate()`, and `LateUpdate()`, respectively. These are ordinary C# events and run on every corresponding loop iteration.

Duplicate managers destroy themselves without changing the surviving singleton's state.

## 📄Initialization

### ResetStatics()

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
private static void ResetStatics ()
```

Clears `_instance` and resets `_isQuitting` to `false` when the runtime initializes, including when entering Play Mode without domain reload. This method is not editor-only. Only application shutdown sets `_isQuitting`; destroying a manager merely clears its singleton reference if it was the active instance.
