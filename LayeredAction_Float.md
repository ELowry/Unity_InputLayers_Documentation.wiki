**Namespace:** `Lowry.UI.InputLayers`

```csharp
[Serializable]
public class LayeredAction_Float : LayeredActionStateful<float>
```

> Extends the [LayeredActionStateful](LayeredActionStateful) class, typing it to a `float` value.

## 💡General Information

A stateful variant of [LayeredAction](LayeredAction) that polls a `float` value and exposes value-update events. Held nonzero input notifies on every selected tick; each loop independently sends one zero after release, layer deactivation, or action disabling. Unchanged zero samples are skipped.

Use it with actions that support `ReadValue<float>()`, such as trigger pressure or 1D axis input.

### Usage

Declare a serialized field in your component and configure its action, layer, and update mode in the Inspector:

```csharp
[SerializeField] private LayeredAction_Float _axis;
```

Subscribe with `_axis.onValueUpdated.Subscribe(callback, false)`, keep the returned `IDisposable` for cleanup, and call `Enable` with the required action/map flags. Activate the configured layer separately. See the [full usage example](LayeredActionStateful#usage).

This class declares no additional fields or methods. Its events and enable/disable API are inherited from [LayeredActionStateful<float>](LayeredActionStateful). Missing or disabled input actions produce zero samples; an incompatible control value type remains a configuration error. Enable and disable silently reset cached values, and re-enabling applies changed update-mode flags. See [polling behavior](LayeredActionStateful#polling-behavior) for callback semantics.
