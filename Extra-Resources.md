## Usefull Classes

The following are tool classes included with InputLayers:

- [SingletonScriptableObject](SingletonScriptableObject): A useful tool to store references accessible from anywhere.
- [PseudoSerializableDictionary](PseudoSerializableDictionary): A dictionary-like structure that can be serialized.
- [StackableList](StackableList): A stack-like list class.

## Advanced Logging

When using InputLayers, you are likely to notice the formatted logging that it uses. This is the result of custom versions of default Unity classes with built-in extended logging functionality:

| Original Class                                                                       | Custom Class          |
| ------------------------------------------------------------------------------------ | --------------------- |
| [MonoBehavior🔗](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html)        | `LowryBehavior`       |
| [ScriptableObject🔗](https://docs.unity3d.com/ScriptReference/ScriptableObject.html) | `LowryScriptable`     |
| [Editor🔗](https://docs.unity3d.com/ScriptReference/Editor.html)                     | `LowryEditor`         |
| [EditorWindow🔗](https://docs.unity3d.com/ScriptReference/EditorWindow.html)         | `LowryEditorWindow`   |
| [PropertyDrawer🔗](https://docs.unity3d.com/ScriptReference/PropertyDrawer.html)     | `LowryPropertyDrawer` |

These custom classes offer a number of logging tools designed to perform well, and offer better visual clarity when reading logs in the Unity Editor, as well as when exported. Here is a list of the built-in features, and how they can be used/configured:

### Logging Methods

The core idea is to replace standard logging methods with custom variants that inject visual information to help identify the class they originate from, and display objects in a human-readable way using JSON.

| Original Class                                                                         | Custom Class   |
| -------------------------------------------------------------------------------------- | -------------- |
| [Debug.Log()🔗](https://docs.unity3d.com/ScriptReference/Debug.Log.html)               | `LogMsg()`     |
| [Debug.LogWarning()🔗](https://docs.unity3d.com/ScriptReference/Debug.LogWarning.html) | `LogWarning()` |
| [Debug.LogError()🔗](https://docs.unity3d.com/ScriptReference/Debug.LogError.html)     | `LogError()`   |

> **Note:** Some variants, like `LowryEditor` may not include the full suite of logging tools as InputLayers does not require them in that context.

#### Example

```csharp
// Standard approach to logging
Debug.LogWarning("Beware!");
Debug.Log("Something happened", _contextObject);

// Custom logging approach
LogWarning("Beware!");
LogMsg(_objectToDisplayAsJson, "Something happened");
```

#### Optimization

For optimization purposes, it is recommended to avoid passing formatted strings, and instead pass elements as arguments:

```csharp
// DO NOT DO THIS
LogMsg($"A log about {_name}");

// Do this instead
LogMsg("A log about {0}", _name);
```

### Toggling Debug

An extra feature of these classes is the ability to enable or disable logging for each individual class or class instance either through code, or directly within the Unity inspector.

This is accomplished using a pair of field:

#### \_debug

```csharp
private bool d_debug;
```

> Exposes a toggle in the inspector that only allows an instance of this class to display custom log messages if it is set to `true`.

#### d_debugOverride

```csharp
protected static bool d_debugOverride;
```

> If overridden to `false`, this value will override [d_debug](#d_debug) and disable custom logging for all instances of this class.

### Automatic Styling

When using the above methods, a colorful title can be injected before the log. This is designed to help quickly and easily distinguish the source of the log.

In order to use this functionality, your class inhabiting from a custom "Lowry" class will need to override the `d_logHeader` value:

```csharp
protected override string d_logHeader => "[The name of the class, or some other identifyer]";
```

> For visual clarity, InputLayers always puts these titles betwee, brackets.

#### Color

By default, different colors are used for various class types:

| Class                 | Default Color                                                         |
| --------------------- | --------------------------------------------------------------------- |
| `LowryBehavior`       | ![#8c6119](https://placehold.co/15x15/8c6119/8c6119.png) headerOrange |
| `LowryScriptable`     | ![#a6415a](https://placehold.co/15x15/a6415a/a6415a.png) headerPink   |
| `LowryEditor`         | ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen  |
| `LowryEditorWindow`   | ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen  |
| `LowryPropertyDrawer` | ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen  |

However, in the case of `LowryBehavior` and `LowryScriptable` classes, the color can be overridden like this:

```csharp
protected override Log.Colors d_logHeaderColor => Log.Colors.headerGrass;
```

Here is the list of available colors; which can be modified by editing the `Lowry.Utils.Logs` file:

- ![#8c6119](https://placehold.co/15x15/8c6119/8c6119.png) headerOrange
- ![#a6415a](https://placehold.co/15x15/a6415a/a6415a.png) headerPink
- ![#7d7329](https://placehold.co/15x15/7d7329/7d7329.png) headerGrass
- ![#5c1bab](https://placehold.co/15x15/5c1bab/5c1bab.png) headerPurple
- ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen
- ![#871f51](https://placehold.co/15x15/871f51/871f51.png) headerWine
