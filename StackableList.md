**Namespace:** `Lowry.Utils.CodeExtensions`

```csharp
public sealed class StackableList<T> : IReadOnlyList<T>
```

> Stores a "stack" of unique items.
>
> Using [Push](#pusht) will add/move an item to the top of the list [Top](#top).  
> Using [Pop](#popt) will remove a specified item and return a result describing the removal, not the removed item.

## 💡General Information

Items are unique according to `EqualityComparer<T>.Default`, not necessarily reference identity. The top is the last item in index order. Indexing and enumeration run from the bottom to the top, unlike `Stack<T>` enumeration.

`T` has no generic constraints. There is an implicit public parameterless constructor that creates an empty list; there is no collection constructor. Reference and nullable types can store `null`.

Upon popping, a [StackableListPopResults](StackableListPopResults) is returned to indicate whether the item was:

- Removed from the top, and the top spot taken by another item.
- Removed from the top, but the list is now empty.
- Removed from anywhere but the top of the list.
- Not found in the list.

## 📄Enums

### PopResult

```csharp
public enum PopResult
{
	notFound,
	removedFromTop_Replaced,
	removedFromTop_Empty,
	removed
}
```

## 📄Properties

### Top

```csharp
public T Top { get; }
```

> _**Returns:** the last item, or `default(T)` if the list is empty. A stored default value is indistinguishable from an empty list through this property alone; check `Count`._

### Count

```csharp
public int Count { get; }
```

> _**Returns:** how many items are currently in the stack._

### this[int]

```csharp
public T this[int index] { get; }
```

> _**Returns:** the item found at the specified `index`._

An invalid index throws `ArgumentOutOfRangeException`.

## 📄Methods

### Push(T)

```csharp
public T Push (T item)
```

> Adds an item to the top, or removes an equal item from below the top and appends the supplied item. If the list is nonempty and the supplied item already equals `Top`, the list is unchanged.
>
> **_Returns:_**
>
> - If the list is nonempty and `item` equals `Top`, returns the supplied `item`, which need not be the same reference as the stored top item.
> - Otherwise, returns the previous `Top`, or `default(T)` when adding to an empty list.

The return value alone cannot reliably distinguish these cases when default values are stored.

An empty list accepts any value, including `default(T)`, such as `0` for `int`, `false` for `bool`, or `null` for reference types.

### Pop(T)

```csharp
public StackableListPopResults<T> Pop (T item)
```

> Try to remove an item from the stack.
>
> _**Returns:** A [StackableListPopResults](StackableListPopResults) with a [PopResult](#popresult) describing the removal. Its `item` is the new top only for `removedFromTop_Replaced`; it is `default(T)` for every other result._

### Clear()

```csharp
public void Clear ()
```

> Clears all items from the stack.

### GetEnumerator()

```csharp
public IEnumerator<T> GetEnumerator ()
```

> _**Returns:** an enumerator that iterates in index order, from bottom to top. Nongeneric enumeration is also supported. Changes to the underlying list invalidate its enumerators._

### FindIndex(Predicate<T>)

```csharp
public int FindIndex (Predicate<T> match)
```

> Returns the zero-based index of the first matching item, or `-1` if none matches. A `null` predicate throws `ArgumentNullException`.

### IndexOf(T)

```csharp
public int IndexOf (T item)
```

> Returns the zero-based index of the first equal item, or `-1` if it is not found.

### Contains(T)

```csharp
public bool Contains (T item)
```

> Determines whether the items contain a specified element by using the default equality comparer.

### Find(Predicate<T>)

```csharp
public T Find (Predicate<T> match)
```

> Returns the first matching item in index order, or `default(T)` if none matches. A `null` predicate throws `ArgumentNullException`.

### Exists(Predicate<T>)

```csharp
public bool Exists (Predicate<T> match)
```

> Determines whether the items contain elements that match the conditions defined by the specified predicate.

A `null` predicate throws `ArgumentNullException`.
