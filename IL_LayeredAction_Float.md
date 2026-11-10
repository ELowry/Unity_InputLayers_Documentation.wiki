**Namespace:** `Lowry.UI.InputLayers`

```csharp
public sealed class IL_LayeredAction_Float : IL_LayeredActionStateful<LayeredAction_Float, float>
```

> Extends the [IL_LayeredActionStateful](IL_LayeredActionStateful) class, typing it to a `float` value.

> **For use in the Inspector only.**  
> Allows the use of a stateful [LayeredAction_Float](LayeredAction_Float) in the Unity inspector.

## 💡General Information

This script is designed to expose a [LayeredAction_Float](LayeredAction_Float) in the Unity Inspector.

It lets you assign a Unity [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.20/api/UnityEngine.InputSystem.InputAction.html) to a specific [IL_Layer](IL_Layer), and then control both the layer and InputAction through configuring its fields in the inspector. The underlying action polls a `float` in the selected update loops and forwards value updates to [\_onValueUpdatedEvent](#_onvalueupdatedevent). Held nonzero input notifies on every selected tick; each loop sends one zero after release, layer deactivation, or action disabling, then skips unchanged zero samples.

### Usage

Add this component, select an action that supports `ReadValue<float>()`, configure its layer and update mode, and connect the value-updated UnityEvent in the Inspector. See [IL_LayeredActionStateful](IL_LayeredActionStateful#usage) for startup and lifecycle controls and [LayeredActionStateful](LayeredActionStateful#polling-behavior) for polling and callback behavior. This class adds no methods of its own.

## 📄Properties

### \_\_layeredAction

```csharp
protected override LayeredAction_Float __layeredAction => _layeredAction;
```

> Overrides the base class property to provide the explicitly assigned [\_layeredAction](#_layeredaction) to its inherited workflow methods.

### \_\_onValueUpdatedEvent

```csharp
protected override UnityEvent<float> __onValueUpdatedEvent => _onValueUpdatedEvent;
```

> Overrides the base class property to provide the explicitly assigned [\_onValueUpdatedEvent](#_onvalueupdatedevent) to its inherited workflow methods.

## 📄Fields

### \_layeredAction

```csharp
private LayeredAction_Float _layeredAction;
```

> Serialized [LayeredAction_Float](LayeredAction_Float) containing the action, layer, and update-mode configuration.

### \_onValueUpdatedEvent

```csharp
private UnityEvent<float> _onValueUpdatedEvent;
```

> Serialized UnityEvent receiving notifications from all three stateful events on [\_layeredAction](#_layeredaction). The underlying action uses zero when the input action is missing or disabled, or the layer is inactive; the forwarding handler does not perform another layer check. Enabling and disabling reset cached values without invoking this event.
