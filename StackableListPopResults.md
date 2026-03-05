**Namespace:** `Lowry.Utils.CodeExtensions`

```csharp
public readonly struct StackableListPopResults<T>
```

## 💡General Information

Used to indicate when a [StackableList](StackableList).[Pop(T)](StackableList#PopT) method call resulted in the item being:

- Removed from the top, and the top spot taken by another item.
- Removed from the top, but the list is now empty.
- Removed from anywhere but the top of the list.
- Not found in the list.

## 📄Properties

### item

```csharp
public T item { get {...} }
```

> Used to store the new item at the top of the [StackableList](StackableList) if the item that was [StackableList](StackableList).[Pop(T)](StackableList#PopT)ed was previously at the top.

### result

```csharp
public StackableList<T>.PopResult result { get {...} }
```

> Used to store the type of result a [StackableList](StackableList).[Pop(T)](StackableList#PopT) action resulted in in the form of a [StackableList](StackableList).[PopResult](StackableList#PopResult).

## 📄Constructor

```csharp
public StackableListPopResults (T item_, StackableList<T>.PopResult result_) {...}
```

## 📄Methods

### ToString()

```csharp
public override string ToString () {...}
```

> **_Returns:_ a human-readable string representing the object.**
