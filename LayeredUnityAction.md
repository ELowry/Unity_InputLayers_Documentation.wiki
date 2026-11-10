**Namespace:** `Lowry.UI.InputLayers`

```csharp
internal sealed class LayeredUnityAction : LayeredAction
```

> Extends the [LayeredAction](LayeredAction) class to trigger corresponding [UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)s[🔗](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html) when its delegates are performed.

## 💡General Information

This class is used to make [LayeredAction](LayeredAction)s accessible in situations where [UnityEvent](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)s[🔗](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html) are preferable to standard delegates.

This is an internal helper, not a component you can add to a GameObject. The current [IL_LayeredAction](IL_LayeredAction) component uses a regular `LayeredAction` and subscribes to its bindable fields; it does not use `LayeredUnityAction`.

The overrides call their base handlers, then check the layer again before invoking the matching UnityEvent. The public inherited `PerformAction()`, `StartAction()`, and `CancelAction()` methods do not pass through these overrides and do not invoke these UnityEvents.

## 📄Events

### onPerformedUnityEvent

```csharp
public UnityEvent onPerformedUnityEvent;
```

> Triggered when [base](LayeredAction 'LayeredAction').[\_action](LayeredAction#_action) gets Performed **and** [base](LayeredAction 'LayeredAction').[\_layer](LayeredAction#_layer) is active.

### onStartedUnityEvent

```csharp
public UnityEvent onStartedUnityEvent;
```

> Triggered when [base](LayeredAction 'LayeredAction').[\_action](LayeredAction#_action) gets Started **and** [base](LayeredAction 'LayeredAction').[\_layer](LayeredAction#_layer) is active.

### onCanceledUnityEvent

```csharp
public UnityEvent onCanceledUnityEvent;
```

> Triggered when [base](LayeredAction 'LayeredAction').[\_action](LayeredAction#_action) gets Canceled **and** [base](LayeredAction 'LayeredAction').[\_layer](LayeredAction#_layer) is active.

## 📄Methods

### ActionPerformed(InputAction.CallbackContext)

```csharp
protected override void ActionPerformed(InputAction.CallbackContext context) {...}
```

> Must be called as a result of [base](LayeredAction 'LayeredAction').[\_action](LayeredAction#_action) being Performed.

### ActionStarted(InputAction.CallbackContext)

```csharp
protected override void ActionStarted(InputAction.CallbackContext context) {...}
```

> Must be called as a result of [base](LayeredAction 'LayeredAction').[\_action](LayeredAction#_action) being Started.

### ActionCanceled(InputAction.CallbackContext)

```csharp
protected override void ActionCanceled(InputAction.CallbackContext context) {...}
```

> Must be called as a result of [base](LayeredAction 'LayeredAction').[\_action](LayeredAction#_action) being Canceled.
