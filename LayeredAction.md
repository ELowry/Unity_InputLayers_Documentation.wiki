**Namespace:** `namespace Lowry.UI.InputLayers`
```csharp
public class LayeredAction
```
> Used to represent an [IL_Action](IL_Action) and register its [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html), but filtered to only fire when the desired [InputLayer](InputLayer) ([_layer](#_layer)) is active.


## 💡General Information

This class is used as a filtering system for Unity's [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html) within the context of InputLayers.

The core concept is that events raised by the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html) will only be passed onto this script's [delegates](#📄Delegates) if the [_layer](#_layer) it is registered under is active.

### Usage
This class is designed to be exposed as a [serialized field🔗](https://docs.unity3d.com/ScriptReference/SerializeField.html) within your own scripts in order to expose its custom property drawer in your Unity Inspector.

This allows you to easily select a specific [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html) and the [InputLayer](InputLayer) it should be registered to.

Then, you can simply react to its [delegates](#📄Delegates) in order to perform the desired actions.

> ***Tip:** In cases where another type of input should trigger the same effect as this [LayeredAction](#) (such as clicking on a button instead of using a controller input to activate it), then you can filter it based on [_layer](#_layer).[_isActive](InputLayer#_isActive), or use the [_layer](#_layer).[onActivated](InputLayer#onActivated) and [_layer](#_layer).[onDeactivated](InputLayer#onDeactivated) events to know if the action's layer is currently active.*


## 📄Fields

### _action
```csharp
private IL_Action _action;
```
> Used to represent the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html) this acts as a filtered pass-through for.

## _layer
```csharp
public InputLayer _layer;
```
> The [InputLayer](InputLayer) that must be active for these actions to be performed.


## 📄Properties

### _name
```csharp
public string _name { get {...} }
```
> The name of the [InputAction🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputAction.html) this acts as a filtered pass-through for.


## 📄Delegates

### onPerformedEvent
```csharp
public event Action<CallbackContext> onPerformedEvent;
```
> Triggered when [_action](#_action) gets Performed **and** [_layer](#_layer) is active.

### onStartedEvent
```csharp
public event Action<CallbackContext> onStartedEvent;
```
> Triggered when [_action](#_action) gets Started **and** [_layer](#_layer) is active.

### onCanceledEvent
```csharp
public event Action<CallbackContext> onCanceledEvent;
```
> Triggered when [_action](#_action) gets Calceled **and** [_layer](#_layer) is active.


## 📄Methods

### Enable(bool, bool)
```csharp
public void Enable (bool enableMap = false, bool enableAction = false) {...}
```
> Initializes this action, enabling it and/or the entire map it belongs to.<br/>
> The map will remain enabled as long as <see cref="LayeredAction"/>s that belong to it are enabled.
>
> **Parameters:**<br/>
> * **enableMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be enabled.<br/>
> The map will remain enabled as long as [LayeredAction](#)s that belong to it are enabled.
> * **enableAction**: If `true`, the action will be "manually" enabled.

### Disable(bool, bool)
```csharp
public void Disable (bool disableMap = false, bool disableAction = false)
```
> Closes down this action, disabling it and/or the entire map it belongs to.<br/>
> The map will remain enabled as long as [LayeredAction](#)s that belong to it are enabled.
>
> **Parameters:**<br/>
> * **disableMap**: If `true`, the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to will be disabled.<br/>
> The map will remain enabled as long as [LayeredAction](#)s that belong to it are enabled.
> * **disableAction**: If `true`, the action will be "manually" disabled.

### EnableMap()
```csharp
public void EnableMap () {...}
```
> Enables the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to.

### DisableMap()
```csharp
public void DisableMap () {...}
```
> Tires to disable the [InputActionMap🔗](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.6/api/UnityEngine.InputSystem.InputActionMap.html) this action belongs to.

### ActionPerformed(InputAction.CallbackContext)
```csharp
public virtual void ActionPerformed (InputAction.CallbackContext context) {...}
```
> Must be called as a result of [_action](#_action) being Performed.

### ActionStarted(InputAction.CallbackContext)
```csharp
public virtual void ActionStarted (InputAction.CallbackContext context) {...}
```
> Must be called as a result of [_action](#_action) being Started.

### ActionCanceled(InputAction.CallbackContext)
```csharp
public virtual void ActionCanceled (InputAction.CallbackContext context) {...}
```
> Must be called as a result of [_action](#_action) being Canceled.