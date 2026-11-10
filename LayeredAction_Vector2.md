**Namespace:** `Lowry.UI.InputLayers`

```csharp
[Serializable]
public class LayeredAction_Vector2 : LayeredActionStateful<Vector2>
```

> Extends the [LayeredActionStateful](LayeredActionStateful) class, typing it to a `Vector2` value.

## 💡General Information

A stateful variant of [LayeredAction](LayeredAction) that polls a `Vector2` value and exposes value-update events. Held nonzero input notifies on every selected tick; each loop independently sends one zero vector after release, layer deactivation, or action disabling. Unchanged zero samples are skipped.

Use it with actions that support `ReadValue<Vector2>()`, such as player movement, thumbsticks, or mouse look input.

### Usage

Declare a serialized field in your component and configure its action, layer, and update mode in the Inspector:

```csharp
[SerializeField] private LayeredAction_Vector2 _movement;
```

Subscribe with `_movement.onValueUpdated.Subscribe(callback, false)`, keep the returned `IDisposable` for cleanup, and call `Enable` with the required action/map flags. Activate the configured layer separately. See the [full usage example](LayeredActionStateful#usage), substituting this type and a `Vector2` callback.

This class declares no additional fields or methods. Its events and enable/disable API are inherited from [LayeredActionStateful<Vector2>](LayeredActionStateful). Missing or disabled input actions produce zero samples; an incompatible control value type remains a configuration error. Enable and disable silently reset cached values, and re-enabling applies changed update-mode flags. See [polling behavior](LayeredActionStateful#polling-behavior) for callback semantics.
