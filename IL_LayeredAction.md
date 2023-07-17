**Namespace:** `namespace Lowry.UI.InputLayers`
```csharp
public sealed class IL_LayeredAction : MonoBehaviour
```
> **For use in the Inspector only.**<br/>
> Allows the use of [LayeredAction](LayeredAction)s in the Unity inspector.


## 💡General Information

This script is designed to expose a [LayeredAction](LayeredAction) in the Unity Inspector.

It lets you assign a Unity [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html) to a specific [IL_Layer](IL_Layer), and then control both the layer and InputAction through configuring its [fields](#📄Fields) in the inspector and by calling its public [methodds](#📄Methods).

Along with the [IL_LayerToggle](IL_LayerToggle) script, it lets you make full use of InputLayers directly from within the Unity Editor interface.


## 📄Fields

### _layeredAction
```csharp
private LayeredAction _layeredAction;
```
> Defines the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html) that will trigger the [_onEventTriggered](#_onEventTriggered) IF the correct [IL_Layer](IL_Layer) is active.

### _eventTypeUsed
```csharp
private ActionEventType _eventTypeUsed = ActionEventType.performed;
```
> Determines whether [_onEventTriggered](#_onEventTriggered) will trigger when the [_layeredAction](#_layeredAction)'s [onStartedEvent](LayeredAction#onStartedEvent), [onPerformedEvent](LayeredAction#onPerformedEvent) or [onCanceledEvent](LayeredAction#onCanceledEvent) is called.

### _onEventTriggered
```csharp
private UnityEvent _onEventTriggered;
```
> Will be triggered when [_layeredAction](#_layeredAction)'s event corresponding to the value of [_eventTypeUsed](#_eventTypeUsed) is called IF its corresponding [IL_Layer](IL_Layer) is active.

### _enableOnStart
```csharp
private bool _enableOnStart = true;
```
> If `true`, [_layeredAction](#_layeredAction) will be enabled when the object is loaded.

### _enableActionMapOnStart
```csharp
private bool _enableActionMapOnStart = true;
```
> If `true`, [_layeredAction](#_layeredAction)'s [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputActionMap.html) will be enabled when the object is loaded.

### _enableInputActionOnStart
```csharp
private bool _enableInputActionOnStart = true;
```
> If `true`, [_layeredAction](#_layeredAction).[_action](LayeredAction#_action) ([InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html)) will be enabled when the object is loaded.

### _disableOnDestroy
```csharp
private bool _disableOnDestroy = true;
```
> If `true`, [_layeredAction](#_layeredAction) will be disabled when the object destroyed.

### _disableActionMapOnDestroy
```csharp
private bool _disableActionMapOnDestroy = false;
```
> If `true`, [_layeredAction](#_layeredAction).[_action](LayeredAction#_action) ([InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html)) will be disabled when the object is destroyed.

### _disableInputActionOnDestroy
```csharp
private bool _disableInputActionOnDestroy = false;
```
> If `true`, [_layeredAction](#_layeredAction).[_action](LayeredAction#_action) ([InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html)) will be disabled when the object is destroyed.

### _activateLayerOnStart
```csharp
private bool _activateLayerOnStart = true;
```
> If `true`, [_layeredAction](#_layeredAction).[_layer](LayeredAction#_layer_) ([InputLayer](InputLayer)) will be enabled when the object is loaded.

### _deactivateLayerOnDestroy
```csharp
private bool _deactivateLayerOnDestroy = true;
```
> If `true`, [_layeredAction](#_layeredAction).[_layer](LayeredAction#_layer_) ([InputLayer](InputLayer)) will be disabled when the object is destroyed.


## 📄Methods

### Enable()
```csharp
public void Enable ()
```
> Calls [EnableWithParameters()](#EnableWithParameters(bool,%20bool)) with default values of `enableActionMap = true` and `enableInputAction = true`.

### EnableWithParameters(bool, bool)
```csharp
public void EnableWithParameters (bool enableActionMap, bool enableInputAction)
```
> Enables this script's <see cref="_layeredAction"/> and registers the appropriate event based on <see cref="_eventTypeUsed"/>.
>
> **Parameters:**
> * **enableActionMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be enabled.<br/>
> The map will remain enabled as long as [LayeredAction](LayeredAction)s that belong to it are enabled.
> * **enableInputAction**: If `true`, the action will be "manually" enabled.

### Disable()
```csharp
public void Disable ()
```
> Calls [EnableWithParameters()](#DisableWithParameters(bool,%20bool)) with default values of `disableActionMap = false` and `disableInputAction = false`.

### DisableWithParameters(bool, bool)
```csharp
public void DisableWithParameters (bool disableActionMap, bool disableInputAction)
```
> Disables this script's <see cref="_layeredAction"/> and unregisters the appropriate event based on <see cref="_eventTypeUsed"/>.
>
> **Parameters:**
> * **disableActionMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be disabled.<br/>
> The map will remain enabled as long as [LayeredAction](LayeredAction)s that belong to it are enabled.
> * **disableInputAction**: If `true`, the action will be "manually" disabled.

### DisableActionMap()
```csharp
public void DisableActionMap ()
```
> Disables the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to.

### ActivateLayer()
```csharp
public void ActivateLayer ()
```
> Activates the [IL_Layer](IL_Layer) that [_layeredAction](#_layeredAction).[_action](LayeredAction#_action) belongs to.

### DeactivateLayer()
```csharp
public void DeactivateLayer ()
```
> Deactivates the [IL_Layer](IL_Layer) that [_layeredAction](#_layeredAction).[_action](LayeredAction#_action) belongs to.

### OnStartedEvent(CallbackContext)
```csharp
private void OnStartedEvent (CallbackContext context)
```
> Triggered when [_layeredAction](#_layeredAction) is triggered **IF** [_eventTypeUsed](#_eventTypeUsed) has a value of [ActionEventType](#ActionEventType).`started`.

### OnPerformedEvent(CallbackContext)
```csharp
private void OnPerformedEvent (CallbackContext context)
```
> Triggered when [_layeredAction](#_layeredAction) is triggered **IF** [_eventTypeUsed](#_eventTypeUsed) has a value of [ActionEventType](#ActionEventType).`performed`.

### OnCanceledEvent(CallbackContext)
```csharp
private void OnCanceledEvent (CallbackContext context)
```
> Triggered when [_layeredAction](#_layeredAction) is triggered **IF** [_eventTypeUsed](#_eventTypeUsed) has a value of [ActionEventType](#ActionEventType).`canceled`.


## 📄Enums

### ActionEventType
```csharp
public enum ActionEventType
{
	started,
	performed,
	canceled
}
```
> Used to select the type of [LayeredAction](LayeredAction) delegates this script should call the [_onEventTriggered](#_onEventTriggered) UnityEvent for in the inspector.