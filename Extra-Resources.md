## Useful Classes

The following are tool classes included with InputLayers:

- [SingletonScriptableObject<T>](SingletonScriptableObject): A ScriptableObject base class with a static `Instance` lookup.
- [BindableAction<T>](BindableAction): An action that can trigger immediately when initially registered, and can be bound to a `MonoBehaviour` to automatically unsubscribe when destroyed.
- [BindableList<T>](BindableList): A list that triggers events when items are added, removed, or cleared, and can automatically unsubscribe when bound to a `MonoBehaviour`.
- [StackableList<T>](StackableList): A list of unique items with push and targeted removal operations.

## Advanced Logging

InputLayers uses base classes that wrap Unity logging through `LowryLogging`:

| Original Class                                                                       | Custom Class          |
| ------------------------------------------------------------------------------------ | --------------------- |
| [MonoBehaviour🔗](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)        | `LowryBehaviour`       |
| [ScriptableObject🔗](https://docs.unity3d.com/ScriptReference/ScriptableObject.html) | `LowryScriptable`     |
| [Editor🔗](https://docs.unity3d.com/ScriptReference/Editor.html)                     | `LowryEditor`         |
| [EditorWindow🔗](https://docs.unity3d.com/ScriptReference/EditorWindow.html)         | `LowryEditorWindow`   |
| [PropertyDrawer🔗](https://docs.unity3d.com/ScriptReference/PropertyDrawer.html)     | `LowryPropertyDrawer` |

`LowryBehaviour` and `LowryScriptable` are in `Lowry.Utils.CodeExtensions`; the editor classes, `LowryLogging`, and `Log` are in `Lowry.Utils`.

### Logging Methods

The protected logging methods can add a header and, for components, the GameObject name. Object-first overloads serialize the object using `JsonUtility.ToJson(obj, true)`; string-first overloads log a message and can accept a Unity object as context.

| Original Class                                                                         | Custom Class   |
| -------------------------------------------------------------------------------------- | -------------- |
| [Debug.Log()🔗](https://docs.unity3d.com/ScriptReference/Debug.Log.html)               | `LogMsg()`     |
| [Debug.LogWarning()🔗](https://docs.unity3d.com/ScriptReference/Debug.LogWarning.html) | `LogWarning()` |
| [Debug.LogError()🔗](https://docs.unity3d.com/ScriptReference/Debug.LogError.html)     | `LogError()`   |

`LowryBehaviour` and `LowryScriptable` provide message, warning, and error overloads for formatting, object serialization, context, and message color. `LowryEditor` and `LowryEditorWindow` provide only `LogMsg(string, Object = null)`, `LogMsg(object, string)`, and `LogError(string)`. `LowryPropertyDrawer` provides `LogMsg(string, Object = null)`, `LogWarning(string)`, and `LogError(string)`. Here, `Object` means `UnityEngine.Object`. All five expose the protected `d_logger` property for access to `LowryLogging`.

#### Example

Inside a `LowryBehaviour` or `LowryScriptable` subclass:

```csharp
// Standard approach to logging
Debug.LogWarning("Beware!");
Debug.Log("Something happened", _contextObject);

// Custom logging approach
LogWarning("Beware!");
LogMsg((object)_objectToDisplayAsJson, "Something happened");
```

#### Optimization

Pass a format string and arguments to defer string formatting until logging is enabled. Interpolation at the call site runs even when logging is disabled. Argument expressions still run in either case, so this is not a guarantee of zero allocations. Here, `_name` is a string:

```csharp
// DO NOT DO THIS
LogMsg($"A log about {_name}");

// Do this instead
LogMsg("A log about {0}", _name);
```

### Toggling Debug

`LowryBehaviour` and `LowryScriptable` use the following fields and `Util_CmdArgs.Instance.displayDebug` to gate all custom messages, warnings, and errors. This does not affect direct calls to `Debug.Log`, `Debug.LogWarning`, or `Debug.LogError`.

The debug gate is evaluated on each access. Changes to these fields, including changes in the Inspector, affect subsequent logging calls.

#### d_debug

```csharp
[SerializeField]
private bool d_debug = true;
```

> A private, serialized instance field exposed in the Inspector. It must be `true` for that instance to log.

#### d_debugOverride

```csharp
protected static bool d_debugOverride = true;
```

> A protected static field, not an overridable property. Setting it to `false` suppresses subsequent logging calls. Each base class has its own field, shared by its derived classes; it is not a per-subclass toggle. Declaring a same-named field in a derived class does not change the field used by the base class's gate.

#### displayDebug

`Util_CmdArgs.Instance.displayDebug` is always `true` in the Unity Editor. In a player, it is `true` when the `FORCEDEBUG` scripting define is enabled or the executable receives `-displayDebug`. `d_debug` and `d_debugOverride` must also be `true` for logging to be enabled.

`LowryEditor` and `LowryEditorWindow` always create an enabled logger and have no debug toggle. `LowryPropertyDrawer` evaluates `d_debug && Util_CmdArgs.Instance.displayDebug` on each access, where `d_debug` is a protected virtual property that defaults to `true`; it has neither the serialized field nor `d_debugOverride`.

### Automatic Styling

All five base classes provide a virtual `d_logHeader` property, which defaults to `null`. A non-null header is prepended to log messages. Header colors are applied in the Unity Editor; player logs contain plain text without these color tags.

Override the property in a derived class:

```csharp
protected override string d_logHeader => "[MyClass]";
```

> Brackets are part of the supplied string; the logger does not add them.

#### Color

By default, different colors are used for various class types:

| Class                 | Default Color                                                         |
| --------------------- | --------------------------------------------------------------------- |
| `LowryBehaviour`       | ![#8c6119](https://placehold.co/15x15/8c6119/8c6119.png) headerOrange |
| `LowryScriptable`     | ![#a6415a](https://placehold.co/15x15/a6415a/a6415a.png) headerPink   |
| `LowryEditor`         | ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen  |
| `LowryEditorWindow`   | ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen  |
| `LowryPropertyDrawer` | ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen  |

The header color can be overridden in any of these base classes. This example requires `using Lowry.Utils;`:

```csharp
protected override Log.Colors d_logHeaderColor => Log.Colors.headerGrass;
```

`Log.Colors` defines the following values. Their hex codes are set in `Assets/Lowry/Utils/_Scripts/Log.cs`:

- `none`: No color tags.
- ![#8c6119](https://placehold.co/15x15/8c6119/8c6119.png) headerOrange
- ![#a6415a](https://placehold.co/15x15/a6415a/a6415a.png) headerPink
- ![#7d7329](https://placehold.co/15x15/7d7329/7d7329.png) headerGrass
- ![#5c1bab](https://placehold.co/15x15/5c1bab/5c1bab.png) headerPurple
- ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen
- ![#871f51](https://placehold.co/15x15/871f51/871f51.png) headerWine
