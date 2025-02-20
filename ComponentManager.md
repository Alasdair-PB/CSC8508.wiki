# Overview

## Description
Components are handled by the `ComponentManager`. This static system can iterate quickly over all IComponents by type `T` where IComponents of type `T` are stored together in memory. 

# Example code
## Example 1: Basic components

**PhysicsComponent.h**
```
	class PhysicsComponent : public IComponent
	{
	
	};
}
```
**GameInstantiations.cpp**
```
	GameObject* floor = new GameObject();
	PhysicsComponent* phys = floor->AddComponent<PhysicsComponent>();
```

In this sample code we create a new Component inheriting the `IComponent` interface. This Component is then attached to the `GameObject` floor. The `PhysicsComponent` is iterated by using the Physics System so in the next example we'll look at updating and accessing Components with constructors. 

## Methods
### Operator Functions

#### `OperateOnBufferContents<T>(function<void(T*)> func)`
**Description:** Gets the owning GameObject of this Component.
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
**Parameters:**
- `func` (*function<void(T*)>*): the function that operates on each component in the buffer of type `T`.

---

#### `OperateOnBufferContentsAs(std::function<void(T*)> func)`
**Description:** Gets the owning GameObject of this Component.
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
**Parameters:**
- `func` (*function<void(T*)>*): the function that operates on each component in the buffer of type `T`.

---
#### `OperateOnBufferContentsDynamicType(std::function<void(T*)> func)`
**Description:** Gets the owning GameObject of this Component.
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
**Parameters:**
- `func` (*function<void(T*)>*): the function that operates on each component in the buffer of type `T`.

---
#### `OperateOnAllIComponentBufferOperators(std::function<void(IComponent*)> func)`
**Description:** Gets the owning GameObject of this Component.
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
**Parameters:**
- `func` (*function<void(IComponent*)>*): the function that operates on each component in the buffer of type `IComponent`.

---
#### `OperateOnAllINetworkComponentBufferOperators(std::function<void(IComponent*)> func)`
**Description:** Gets the owning GameObject of this Component.
**Parameters:**
- `func` (*function<void(IComponent*)>*): the function that operates on each component in the buffer of type `IComponent`.

---
#### `OperateOnBufferContentsDynamicType(std::function<void(T*)> func)`
**Description:** Gets the owning GameObject of this Component.
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
**Parameters:**
- `func` (*function<void(T*)>*): the function that operates on each component in the buffer of type `T`.

---