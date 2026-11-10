**Namespace:** `Lowry.Utils.CodeExtensions`

```csharp
public readonly struct StackableListPopResults<T>
```

## 💡General Information

Describes the result of [StackableList<T>.Pop(T)](StackableList#popt). `T` has no generic constraints. It does not contain the removed item.

| `result` | Meaning | `item` returned by `Pop` |
| --- | --- | --- |
| `removedFromTop_Replaced` | The top item was removed and another item is now on top. | The new top item. |
| `removedFromTop_Empty` | The top item was removed and the list is now empty. | `default(T)`. |
| `removed` | An item below the top was removed. | `default(T)`. |
| `notFound` | No equal item was found. | `default(T)`. |

## 📄Properties

### item

```csharp
public T item { get; }
```

> The value supplied to the constructor. For results returned by `Pop`, this is the new top only when `result` is `removedFromTop_Replaced`; otherwise it is `default(T)`. Check `result`, since the new top can itself be a default value.

### result

```csharp
public StackableList<T>.PopResult result { get; }
```

> The [PopResult](StackableList#popresult) supplied to the constructor.

## 📄Constructor

```csharp
public StackableListPopResults (T item_, StackableList<T>.PopResult result_)
```

Assigns both properties without validation. Manually constructed results need not follow the combinations returned by `Pop`. A default-initialized struct has `item = default(T)` and `result = notFound`.

## 📄Methods

### ToString()

```csharp
public override string ToString ()
```

> **_Returns:_** `$"(item = {item}, result = {result})"`.
