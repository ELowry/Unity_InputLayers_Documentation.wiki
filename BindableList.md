**Namespace:** `Lowry.Utils.CodeExtensions`

```csharp
public class BindableList<T> : IReadOnlyList<T>
```

> A `List<T>` with the ability to:
>
> - Trigger events when items are added, removed, or cleared.
> - Be bound to a `MonoBehaviour` to unsubscribe when the owner is destroyed.

## 💡General Information

`BindableList<T>` wraps a `List<T>` and reports additions, removals, and clearing through `Subscribe`. The underlying event is private. The indexer is read-only, but the list can be changed through its methods.

`T` has no generic constraints. Duplicate items are allowed, as is `null` for reference and nullable types. Equality-based operations use `EqualityComparer<T>.Default` through the underlying list.

## 📄Enums

### ListChangeType

```csharp
public enum ListChangeType
{
	Added,
	Removed,
	Cleared,
	Replaced
}
```

> Describes the type of mutation that occurred on the list.

The enum is nested in `BindableList<T>`.

## 📄Structs

### ListChangeEvent<U>

```csharp
public readonly struct ListChangeEvent<U>
{
	public readonly ListChangeType _changeType;
	public readonly int _index;
	public readonly U _item;
	public readonly U _previousItem;

	public ListChangeEvent (ListChangeType changeType_, int index_ = -1, U item_ = default, U previousItem_ = default)
	{
		_changeType = changeType_;
		_index = index_;
		_item = item_;
		_previousItem = previousItem_;
	}
}
```

This struct is nested in `BindableList<T>`. `_changeType` and `_item` are readonly fields, not properties. List notifications use `BindableList<T>.ListChangeEvent<T>`.

| Change type | `_item`                                                                    | `_index`                     | `_previousItem`       |
| ----------- | -------------------------------------------------------------------------- | ---------------------------- | --------------------- |
| `Added`     | The added item.                                                            | The new position index.      | `default(T)`          |
| `Removed`   | The argument passed to `Remove`, or the stored item removed by `RemoveAt`. | The former position index.   | `default(T)`          |
| `Cleared`   | `default(T)`                                                               | `-1`                         | `default(T)`          |
| `Replaced`  | The new item.                                                              | The replaced position index. | The overwritten item. |

## 📄Properties

### Count

```csharp
public int Count { get; }
```

> Returns the number of elements in the list.

### this[int]

```csharp
public T this[int index] { get; }
```

> Gets the element at the specified index.

An invalid index throws `ArgumentOutOfRangeException`.

## 📄Constructors

```csharp
public BindableList ()
public BindableList (IEnumerable<T> collection)
```

Creates an empty list or copies the elements of `collection` in enumeration order. Construction does not send notifications. A `null` collection throws `ArgumentNullException`.

## 📄Methods

### List operations

```csharp
public void Add (T item)
public void AddRange (IEnumerable<T> collection)
public void ReplaceAt (int index, T item)
public bool Remove (T item)
public void RemoveAt (int index)
public void Clear ()
public bool Contains (T item)
public int IndexOf (T item)
public IEnumerator<T> GetEnumerator ()
```

| Method          | Behavior                                                                                                                                             |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Add`           | Appends one item, then sends an `Added` notification.                                                                                                |
| `AddRange`      | Copies the collection into a temporary `List<T>`, then appends and notifies once per copied item. An empty collection sends no notifications.        |
| `ReplaceAt`     | Replaces the item at a given index with a new value, sending a single `Replaced` notification containing both the new and previous items.            |
| `Remove`        | Removes the first equal item and sends a `Removed` notification. Returns `true` if an item was removed; otherwise returns `false` without notifying. |
| `RemoveAt`      | Removes the indexed item and sends a `Removed` notification. Invalid indexes are silently ignored, unlike `List<T>.RemoveAt`.                        |
| `Clear`         | Clears the list and sends one `Cleared` notification, even if the list was already empty.                                                            |
| `Contains`      | Returns whether an equal item exists; sends no notification.                                                                                         |
| `IndexOf`       | Returns the first equal item's zero-based index, or `-1`; sends no notification.                                                                     |
| `GetEnumerator` | Enumerates items in index order. Nongeneric enumeration is also supported. Changing the list invalidates its enumerators.                            |

Notifications run synchronously after each change. Changes are not rolled back if a callback throws. `AddRange` snapshots its input before adding anything, so passing the list itself or an enumerable backed by it is supported. An enumeration failure while creating the snapshot adds no items. A `null` collection throws `ArgumentNullException`.

`AddRange` is not atomic: if an addition callback throws, items already added remain in the list and the remaining snapshot items are not added.

### Subscribe(Action<BindableList<T>.ListChangeEvent<T>>)

```csharp
public IDisposable Subscribe (Action<BindableList<T>.ListChangeEvent<T>> callback)
```

> Subscribes to mutation events on the list.
>
> **Parameters:**
>
> - **callback**: The callback to invoke when the list mutates, receiving a `BindableList<T>.ListChangeEvent<T>` payload detailing the mutation.
>
> **_Returns:_** An `IDisposable` token used for unsubscribing.

Subscription does not invoke the callback or report existing items. Duplicate subscriptions are allowed; each token removes one registration. Disposing a token again has no effect. A `null` callback is accepted and does nothing.

### BindTo<T>(MonoBehaviour, Action<BindableList<T>.ListChangeEvent<T>>) _(Extension Method)_

```csharp
public static void BindTo<T> (this BindableList<T> list, MonoBehaviour owner, Action<BindableList<T>.ListChangeEvent<T>> callback)
```

> Binds a callback to a `BindableList<T>` and ties it to a `MonoBehaviour` "owner". Automatically unsubscribes when the `owner` is destroyed.
>
> **Parameters:**
>
> - **list**: The `BindableList<T>` to bind to.
> - **owner**: The `MonoBehaviour` it is bound to.
> - **callback**: The callback to invoke when the list changes.

Requires a valid `list` and `owner`; both are checked before subscribing. The owner's `destroyCancellationToken` is obtained before subscription. This method returns `void` and registers token disposal with that cancellation token. If cancellation registration fails, the subscription is disposed before the exception is rethrown. Disabling the owner does not unsubscribe.

### Lowry base-class helpers

`LowryBehaviour` and `LowryScriptable` each provide this protected helper:

```csharp
protected void BindList<T> (BindableList<T> list, Action<BindableList<T>.ListChangeEvent<T>> callback)
```

`LowryBehaviour.BindList` delegates to the `BindTo` extension and unsubscribes on destruction.  
`LowryScriptable.BindList` stores the subscription in an internal list and disposes stored subscriptions in its protected virtual `OnDisable` and `OnDestroy` methods.

Derived `LowryScriptable` classes that override `OnDisable` or `OnDestroy` must call the corresponding base method to preserve cleanup. There is no `BindTo` extension overload for a `LowryScriptable` owner.

ScriptableObject cleanup does not run in `OnEnable`. Re-establish bindings when the object is enabled again after cleanup.
