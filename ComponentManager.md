# Overview

## Description
Components are handled by the `ComponentManager`. This static system can iterate quickly over all `IComponent`s by type `T` where `IComponent`s of type `T` are stored together in memory. To make operating over `IComponent`s easy, multiple methods are provided in the `ComponentManager` that can be accessed from anywhere by using  `ComponentManager::MethodName`. 

# Example code
## Example 1: Operating on all `IComponent`s of type `T`

**PhysicsSystem.cpp**
```
void PhysicsSystem::ClearForces() {
	ComponentManager::OperateOnBufferContents<PhysicsComponent>(
		[](PhysicsComponent* o) {
			if (o->GetPhysicsObject())
				o->GetPhysicsObject()->ClearForces();
		}
	);
}
```

In this sample code we iterate through all `IComponent`s of type `PhysicsComponent` and execute the lambda function '[](PhysicsComponent* o) {
if (o->GetPhysicsObject())o->GetPhysicsObject()->ClearForces();}'. The type `T`, in this sample code `PhysicsComponent`, must match in both the lambda and template parts of the code. Please note `break;` and `continue;` statements are not accessible to skip items.

## Example 2: Operating on all `IComponent`s that derive from `INetworkComponent`

**NetworkedGame.cpp**
```
INetworkPacket* p = (INetworkPacket*) payload;
ComponentManager::OperateOnAllINetworkComponentBufferOperators(
	[&](IComponent* ic) {	
		INetworkComponent* c = dynamic_cast<INetworkComponent*>(ic);
		if (p->componentID == (c->GetComponentID())) 
		{
			c->ReadEventPacket(*p);
			if (thisServer)
				SendToAllOtherClients(payload, p->ownerID);
		}
	});
}
```

In this sample code we iterate through all `IComponent`s that derive from `INetworkComponent`. `OperateOnAllINetworkComponentBufferOperators` operates on `IComponent`s as `IComponent`s so `dynamic_cast` is used to operate on them as `INetworkComponent`s in this code sample to create data packets for clients. 

## Methods
### Operator Functions

#### `OperateOnBufferContents<T>(function<void(T*)> func)`
**Description:** Executes `func` on all `IComponent`s of types `T`.  
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
**Parameters:**
- `func` (*function<void(T*)>*): the function that operates on each component in the buffer of type `T`.

---

#### `OperateOnBufferContentsAs(std::function<void(T*)> func)`
**Description:** Executes `func` on all `IComponent`s of types `Types` that derived from type `T` as type `T`. `OperateOnBufferContentsAs` exists to allow base classes to call `func` on multiple derived classes casted as the base class.  
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
- `Types` (*typename...*): the component types. Each type in `Types` must derive from `IComponent` to compile and must be derived from type `T`

**Parameters:**
- `func` (*function<void(T*)>*): the function that operates on each component in the buffer of each type provided in `Types`.

---
#### `OperateOnBufferContentsDynamicType(std::function<void(T*)> func)`
**Description:** Executes `func` on all `IComponent` derived from type `T`. Please note this is the least optimal way to execute 'func' on `IComponent`s. `OperateOnBufferContentsDynamicType` iterates over every `IComponent` and checks if they are derived from type `T`.  This should only be used for very niche scenarios where `T` must include all derived types where the derived types are unknown to the compiler. In all other use cases use `OperateOnBufferContentsAs` or specific methods like `OperateOnAllINetworkDeltaComponentBufferOperators` to target a specific derived type that make full use of the `IComponent` buffers.
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
**Parameters:**
- `func` (*function<void(T*)>*): the function that operates on each component in the buffer of type `T`.

— 
#### `OperateOnAllIComponentBufferOperators(std::function<void(IComponent*)> func)`
**Description:** Executes `func` on all `IComponent`s derived from `IComponent`
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
**Parameters:**
- `func` (*function<void(IComponent*)>*): the function that operates on each component in the buffer of type `IComponent`.

---
#### `OperateOnAllINetworkComponentBufferOperators(std::function<void(IComponent*)> func)`
**Description:** Executes `func` on all `IComponent`s derived from the `INetworkComponent` interface
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
**Parameters:**
- `func` (*function<void(IComponent*)>*): the function that operates on each component in the buffer of type `IComponent`.

---
#### `OperateOnAllINetworkDeltaComponentBufferOperators(std::function<void(IComponent*)> func)`
**Description:** Executes `func` on all `IComponent`s derived from the `INetworkDeltaComponent` interface
**Parameters:**
- `func` (*function<void(IComponent*)>*): the function that operates on each component in the buffer of type `IComponent`.

---
#### `AddComponent(Args&&... args)`
**Description:** Adds a component to the ComponentManager. Please note this is only required to be called in `GameObject.h`. Anyone not working on this file should not need to use this function. 
**TParameters**
- `T` (*typename*): the component type. `T` must derive from `IComponent` to compile 
- `Args` (*typename...*): The parameter pack for arguments passed to the constructor of `T`. Args is part of the template definition but does not need to be explicitly specified in the function call. See parameters below for how `Args` is defined on call. 
**Parameters:**
- `args` (*Args&&...*): the arguments for the constructor needed to create a IComponent of type `T`. This will need to include `GameObject*`- a pointer to the GameObject the component is attached to. 
**Returns**
- *T**: a pointer to the created IComponent
---

