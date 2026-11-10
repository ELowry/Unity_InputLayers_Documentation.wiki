**Namespace:** `Lowry.Utils.CodeExtensions`

```csharp
public class BindableAction<T>
```

> An `Action<T>` with the ability to:
>
> - Trigger immediately when initially registered, passing its initial value.
> - Be bound to a `MonoBehaviour` to automatically unsubscribe when it is destroyed.

## 💡General Information

`BindableAction<T>` stores a value and notifies subscribers when that value changes. Its underlying event is private; use `Subscribe` or `BindTo` rather than `+=` or `-=`.

`T` has no generic constraints. Reference and nullable types can store `null`. Direct subscriptions remain registered until their tokens are disposed; `BindTo` ties disposal to a `MonoBehaviour` being destroyed, not disabled.

## 📄Constructor

```csharp
public BindableAction (T initialValue_ = default)
```

Stores `initialValue_` without invoking callbacks.

## 📄Properties

### value

```csharp
public T value { get; set; }
```

> Gets or sets the stored value and triggers the `Action<T>` when changed. Only triggers if the new value is different from the current value (using `EqualityComparer<T>.Default`).

## 📄Methods

### Subscribe(Action<T>, bool)

```csharp
public IDisposable Subscribe (Action<T> callback, bool invokeOnSubscribe = true)
```

> Listen for changes to `value`. Immediately invokes the `callback` with the current `value` upon subscription (unless specified otherwise).
>
> **Parameters:**
>
> - **callback**: Invoked whenever the value changes.
> - **invokeOnSubscribe**: If `true`, immediately invokes the callback with the current value upon subscription.
>
> **_Returns:_** An `IDisposable` token used for unsubscribing.

Callbacks run synchronously. Subscribing the same callback more than once registers it more than once; each token removes its own registration. Disposing a token again has no effect. A `null` callback is accepted and does nothing.

The disposal token is created before the optional initial invocation. If that invocation throws, its registration is removed and the original exception is rethrown.

### Invoke(T)

```csharp
public void Invoke (T value)
```

Stores `value` and invokes subscribers even if it equals the previous value. Callbacks run synchronously; if one throws, the stored value is not rolled back.

### SetValueWithoutNotify(T)

```csharp
public void SetValueWithoutNotify (T value)
```

Stores `value` without invoking subscribers.

### BindTo<T>(MonoBehaviour, Action<T>, bool) _(Extension Method)_

```csharp
public static void BindTo<T> (this BindableAction<T> variable, MonoBehaviour owner, Action<T> callback, bool invokeOnSubscribe = true)
```

> Binds a callback to a `BindableAction<T>` and ties it to a `MonoBehaviour` "owner". Automatically unsubscribes when the `owner` is destroyed.
>
> **Parameters:**
>
> - **variable**: The `BindableAction<T>` to bind to.
> - **owner**: The `MonoBehaviour` it is bound to.
> - **callback**: The callback to invoke when the value changes.
> - **invokeOnSubscribe**: If `true`, immediately invokes the callback with the current value upon binding.

Requires a valid `variable` and `owner`; both are checked before subscribing. The owner's `destroyCancellationToken` is obtained before subscription. This method returns `void` and registers token disposal with that cancellation token. If cancellation registration fails, the subscription is disposed before the exception is rethrown. Disabling the owner does not unsubscribe.

### Lowry base-class helpers

`LowryBehaviour` provides:

```csharp
protected void BindAction<T> (BindableAction<T> variable, Action<T> callback, bool invokeOnSubscribe = true)
```

It delegates to `BindTo`, so the subscription is disposed when the component is destroyed, not merely disabled.

`LowryScriptable` provides:

```csharp
protected void Bind<T> (BindableAction<T> variable, Action<T> callback, bool invokeOnSubscribe = true)
```

It subscribes without an immediate callback, records the token in its ownership list, then optionally invokes `callback` with the current value. This lets lifecycle cleanup find the token if the initial callback destroys the owner. If the callback throws, the token is removed, disposed, and the exception rethrown.

Stored bindings are disposed in `OnDisable` and `OnDestroy`, not `OnEnable`. Re-establish them when the ScriptableObject is enabled again. Derived overrides of these cleanup methods must call the corresponding base implementation.
