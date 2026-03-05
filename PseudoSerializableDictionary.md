**Namespace:** `Lowry.Utils.CodeExtensions`

```csharp
public sealed class PseudoSerializableDictionary<TKey, TValue>
```

## 💡General Information

InputLayers makes use of a serializable "dictionary", which consists instead of a `List` of keys and a `List` of values kept in sync.

This "dictionary" functions a lot like a typical C# [Dictionary🔗](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2).

## 📄Properties

### Keys

```csharp
public List<TKey> Keys { get {...} }
```

> Stores the `TKey` keys of the dictionary.

### Values

```csharp
public List<TValue> Values { get {...} }
```

> Stores the `TValue` values of the dictionary.

### Count

```csharp
public int Count { get {...} }
```

> _**Returns:** the number of elements currently in the dictionary._

## 📄Constructors

### PseudoSerializableDictionary()

```csharp
public PseudoSerializableDictionary () {...}
```

> Initializes a new, empty dictionary.

### PseudoSerializableDictionary(IEnumerable<TKey>, IEnumerable<TValue>)

```csharp
public PseudoSerializableDictionary (IEnumerable<TKey> keys_, IEnumerable<TValue> values_) {...}
```

> Initializes a new dictionary populated with an initial set of keys and values.

## 📄Methods

### Set(TKey, TValue)

```csharp
public void Set (TKey key, TValue value) {...}
```

> Assigns a `value` to a specific `key` in the dictionary.

### Set(KeyValuePair<TKey, TValue>)

```csharp
public void Set (KeyValuePair<TKey, TValue> pair) {...}
```

> Adds a `KeyValuePair` directly to the dictionary.

### Remove(TKey)

```csharp
public bool Remove (TKey key) {...}
```

> Removes the entry at a specific `key` from the dictionary.
>
> _**Returns:** `true` if the `key` was found and removed._

### Remove(KeyValuePair<TKey, TValue>)

```csharp
public bool Remove (KeyValuePair<TKey, TValue> pair) {...}
```

> Removes the entry at a specific `KeyValuePair`'s `key` from the dictionary.
>
> _**Returns:** `true` if the `KeyValuePair`'s `key` was found and removed._

### RemoveAt(int)

```csharp
public bool RemoveAt (int id) {...}
```

> Removes the entry at a specific `id` in the dictionary.
>
> _**Returns:** `true` if the `id` was found and removed._

### ContainsKey(TKey)

```csharp
public bool ContainsKey (TKey key) {...}
```

> _**Returns:** `true` if the `key` was found in the dictionary._

### Contains(KeyValuePair<TKey, TValue>)

```csharp
public bool Contains (KeyValuePair<TKey, TValue> pair) {...}
```

> _**Returns:** `true` if the `KeyValuePair`'s `key` was found in the dictionary._

### ContainsValue(TValue)

```csharp
public bool ContainsValue (TValue value) {...}
```

> _**Returns:** `true` if the `value` was found in the dictionary._

### TryGetValue(TKey, out TValue)

```csharp
public bool TryGetValue (TKey key, out TValue value) {...}
```

> _**Returns:** `true` if the `key` was found in the dictionary, and sets `value` to the corresponding `TValue`._

### Clear()

```csharp
public void Clear () {...}
```

> Clears the contents of the dictionary.

### At(int)

```csharp
public TValue At (int id) {...}
```

> _**Returns:** the `TValue` found at the position `id` in dictionary or `default` if the id is out of bounds._

### At(TKey)

```csharp
public TValue At (TKey key) {...}
```

> _**Returns:** the `TValue` corresponding to the `TKey` in dictionary or throws an `ArgumentOutOfRangeException` if the `TKey` cannot be found in the dictionary._
