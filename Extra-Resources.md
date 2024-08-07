## Advanced Logging

When using InputLayers, you are likely to notice the formatted logging that it uses. This is the result of custom versions of default Unity classes with built-in extended logging functionality:

| Original Class | Custom Class |
|---|---|
| [MonoBehavior🔗](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) | `LowryBehavior` |
| [ScriptableObject🔗](https://docs.unity3d.com/ScriptReference/ScriptableObject.html) | `LowryScriptable` |
| [Editor🔗](https://docs.unity3d.com/ScriptReference/Editor.html) | `LowryEditor` |
| [EditorWindow🔗](https://docs.unity3d.com/ScriptReference/EditorWindow.html) | `LowryEditorWindow` |
| [PropertyDrawer🔗](https://docs.unity3d.com/ScriptReference/PropertyDrawer.html) | `LowryPropertyDrawer` |

These custom classes offer a number of logging tools designed to perform well, and offer better visual clarity when reading logs in the Unity Editor, as well as when exported. Here is a list of the built-in features, and how they can be used/configured:

### Logging Methods

The core idea is to replace standard logging methods with custom variants that inject visual information to help identify the class they originate from, and display objects in a human-readable way using JSON.

| Original Class | Custom Class |
|---|---|
| [Debug.Log()🔗](https://docs.unity3d.com/ScriptReference/Debug.Log.html) | `LogMsg()` |
| [Debug.LogWarning()🔗](https://docs.unity3d.com/ScriptReference/Debug.LogWarning.html) | `LogWarning()` |
| [Debug.LogError()🔗](https://docs.unity3d.com/ScriptReference/Debug.LogError.html) | `LogError()` |

> **Note:**
> Some variants, like `LowryEditor` may not include the full suite of logging tools as InputLayers does not require them in that context.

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

For optimization purposes, it is recommended to avoid passing formatted strings, and instead pas elements as arguments:

```csharp
// DO NOT DO THIS
LogMsg("A log about {_name}").

// Do this instead
LogMsg("A log about {0}", _name)
```

### Automatic Styling

When using the above methods, a colorful title can be injected before the log. This is designed to help quickly and easily distinguish the source of the log.

In order to use this functionality, your class inhabiting from a custom "Lowry" class will need to override the `d_logHeader` value:

```csharp
protected override string d_logHeader => "[The name of the class, or some other identifyer]";
```

> For visual clarity, InputLayers always puts these titles betwee, brackets.

#### Color

By default, different colors are used for various class types:

| Class | Default Color |
|---|---|
| `LowryBehavior` | ![#8c6119](https://placehold.co/15x15/8c6119/8c6119.png) headerOrange |
| `LowryScriptable` | ![#a6415a](https://placehold.co/15x15/a6415a/a6415a.png) headerPink |
| `LowryEditor` | ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen |
| `LowryEditorWindow` | ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen |
| `LowryPropertyDrawer` | ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen |

However, in the case of `LowryBehavior` and `LowryScriptable` classes, the color can be overridden like this:

```csharp
protected override Log.Colors d_logHeaderColor => Log.Colors.headerGrass;
```

Here is the list of available colors; which can be modified by editing the `Lowry.Utils.Logs` file:
* ![#8c6119](https://placehold.co/15x15/8c6119/8c6119.png) headerOrange
* ![#a6415a](https://placehold.co/15x15/a6415a/a6415a.png) headerPink
* ![#7d7329](https://placehold.co/15x15/7d7329/7d7329.png) headerGrass
* ![#5c1bab](https://placehold.co/15x15/5c1bab/5c1bab.png) headerPurple
* ![#2f8f61](https://placehold.co/15x15/2f8f61/2f8f61.png) headerGreen
* ![#871f51](https://placehold.co/15x15/871f51/871f51.png) headerWine


## Pseudo Serializable Dictionary

**Namespace:** `namespace Lowry.Utils.CodeExtensions`
```csharp
public sealed class PseudoSerializableDictionary<TKey, TValue>
```

Input Layers makes use of a serializable "dictionary", which consists instead of a `List` of keys and a `List` of values kept in sync.

This "dictionary" functions a lot like a typical C# [Dictionary🔗](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2):

### Properties

#### Keys
```csharp
public List<TKey> Keys { get {...}, set {...} }
```
> Stores the `TKey` keys of the dictionary.

#### Values
```csharp
public List<TValue> Values { get {...}, set {...} }
```
> Stores the `TValue` values of the dictionary.

#### Count
```csharp
public int Count { get {...} }
```
> ***Returns:** the number of elements currently in the dictionary.*

### Methods

#### Set(TKey, TValue)
```csharp
public void Set (TKey key, TValue value) {...}
```
> Assigns a `value` to a specific `key` in the dictionary.

#### Set(KeyValuePair<TKey, TValue>)
```csharp
public void Set (KeyValuePair<TKey, TValue> pair) {...}
```
> Adds a `KeyValuePair` direcly to the dictionary.

#### Remove(TKey)
```csharp
public void Set (TKey key, TValue value) {...}
```
> Removes the entry at a specific `key` from the dictionary.
>
> ***Returns:** `true` if the `key` was found and removed.*

#### Remove(KeyValuePair<TKey, TValue>)
```csharp
public void Set (KeyValuePair<TKey, TValue> pair) {...}
```
> Removes the entry at a specific `KeyValuePair`'s `key` from the dictionary.
>
> ***Returns:** `true` if the `KeyValuePair`'s `key` was found and removed.*

#### RemoveAt(int)
```csharp
public void RemoveAt (int id) {...}
```
> Removes the entry at a specific `id` in the dictionary.
>
> ***Returns:** `true` if the `id` was found and removed.*

#### Contains(TKey)
```csharp
public void Contains (TKey key) {...}
```
> ***Returns:** `true` if the `key` was found in the dictionary.*

#### Contains(KeyValuePair<TKey, TValue>)
```csharp
public void Contains (KeyValuePair<TKey, TValue> pair) {...}
```
> ***Returns:** `true` if the `KeyValuePair`'s `key` was found in the dictionary.*

#### Clear()
```csharp
public void Clear () {...}
```
> Clears the contents of the dictionary.

#### At(int)
```csharp
public TValue At (int id) {...}
```
> ***Returns:** the `TValue` found at the position `id` in dictionary or `default` if the id is ut of bounds.*

#### At(TKey)
```csharp
public TValue At (TKey key) {...}
```
> ***Returns:** the `TValue` corresponding to the `TKey` in dictionary or throws an `ArgumentOutOfRangeException` if the `TKey` cannot be found in the dictionary.*