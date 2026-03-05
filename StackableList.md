**Namespace:** `Lowry.Utils.CodeExtensions`

```csharp
public sealed class StackableList<T> : IReadOnlyList<T>
```

> Stores a "stack" of unique items.
>
> Using [Push](#PushT) will add/move an item to the top of the list [Top](#Top).  
> Using [Pop](#PopT) will remove an item from the list and return it.

## 💡General Information

This class functions as a hybrid between a [List🔗](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1) and a [Stack🔗](https://learn.microsoft.com/en-us/dotnet/api/system.collections.stack), offering the possibility of pushing (stacking) unique items from a list, and then popping them (pulling them out).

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
public T Top { get {...} }
```

> _**Returns:** the item currently at the top of the stack._

### Count

```csharp
public int Count { get {...} }
```

> _**Returns:** how many items are currently in the stack._

### this[int]

```csharp
public T this[int index] { get {...} }
```

> _**Returns:** the item found at the specified `index`._

## 📄Methods

### Push(T)

```csharp
public T Push (T item) {...}
```

> Try to add a new item to the top of the stack, or move an already present item to the top.
>
> **_Returns:_**
>
> - _If `default` (usually `null`): The item was added to an empty list._
> - _If **same as input**: The item was already at the top if the stack._
> - _If **other item** of type `T`: The item was added to the top of the stack;  
>   This returned item was previously at the top of the stack._

### Pop(T)

```csharp
public StackableListPopResults<T> Pop (T item) {...}
```

> Try to remove an item from the stack.
>
> _**Returns:** A [StackableListPopResults](StackableListPopResults) containing an item of type `T` and a [PopResult](#PopResult) that indicates the result of the action._

### Clear()

```csharp
public void Clear () {...}
```

> Clears all items from the stack.

### GetEnumerator()

```csharp
public IEnumerator<T> GetEnumerator () {...}
```

> _**Returns:** an enumerator that iterates through the items._

### FindIndex(Predicate<T>)

```csharp
public int FindIndex (Predicate<T> match) {...}
```

> Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the first occurrence within the items.

### IndexOf(T)

```csharp
public int IndexOf (T item) {...}
```

> Searches for the specified object and returns the zero-based index of the first occurrence within the items.

### Contains(T)

```csharp
public bool Contains (T item) {...}
```

> Determines whether the items contain a specified element by using the default equality comparer.

### Find(Predicate<T>)

```csharp
public T Find (Predicate<T> match) {...}
```

> Searches for an element that matches the conditions defined by the specified predicate, and returns the first occurrence within the items.

### Exists(Predicate<T>)

```csharp
public bool Exists (Predicate<T> match) {...}
```

> Determines whether the items contain elements that match the conditions defined by the specified predicate.
