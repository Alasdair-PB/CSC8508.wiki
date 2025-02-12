# Overview

## Description
`GameObject` stores a vector of its `IComponent*` components that can be accessed and iterated over with custom `IComponent` logic. Components can be disabled and enabled allowing for systems to be switched on and off without object destruction or creation. The component system allows features to be modularized such that data and logic can be re-used. A `GameObject` can have multiple copies of a single `IComponent` if needed. This can be particularly useful for IComponents like the 'BoundsComponent' where an object may need multiple Colliders for Triggers, Physics and to cover of the full bounds of complex Mesh Structures. Using `IComponent` can allow for the implementaion of `INetworkComponent` a iterface that allows IComponents to define Read, Write, Update in addition to other methods to implement netcoded functionality without needing to touch the netcode systems. Please see the `INetworkComponent` documentation for full details. 

## Performance gains 
Components are handled by the `ComponentManager`. This static system can iterate quickly over all IComponents by type `T` where IComponents of type `T` are stored together in memory. Please see the `ComponentManager` documentation for full details. 

## Future Developments
In the future this `IComponent` will be expanded to allow for `SerializedFields` and compatibility with the `Prefab` system. Please see the documentation for `SerializedFields` and `Prefab` to learn more. 

# Example code
## Example 1: Basic components

**PhysicsComponent.h**
```
	class PhysicsComponent : public IComponent
	{
	public:
		PhysicsComponent(GameObject& gameObject): IComponent(gameObject){}
		~PhysicsComponent();
		PhysicsObject* GetPhysicsObject() const { return physicsObject;}
		void SetPhysicsObject(PhysicsObject* newObject) { physicsObject = newObject;}
	protected:
		PhysicsObject* physicsObject;
	};
}
```
**GameInstantiations.cpp**
```
	GameObject* floor = new GameObject();
	PhysicsComponent* phys = floor->AddComponent<PhysicsComponent>();
```
**GameInstantiations.cpp**
```
```
In this sample code we create a new Component inheriting the `IComponent` interface. This Component is then attatched to the `GameObject` floor. The `PhysicsComponent` is iterated by using the Physics System so in the next example we'll look at updating and accessing Components with constructors. 

## Example 2: Constructors & Virtual Functions

# Example code
## Example 1: Basic components

**MyComponent.h**
```
	class MyComponent: public IComponent
	{
	public:
		MyComponent(GameObject& gameObject, float health, vector<int> myVector) 
			: IComponent(gameObject), health(health), myVector(myVector) {}
		~MyComponent();
		float GetHealth() const { return health;}
		void IcrementHealth(int incrementVal) { health += incrementVal;}
		void AppendMyVector(int incrementVal) { myVector.push_back(incrementVal);}

	protected:
		float health; 
		vector<int> myVector
	};
}
```

**Example.cpp**
```
	GameObject* enemy = new GameObject();
	int initializedHealth = 5;
	vector<int> myVector = {1, 2, 3};
	MyComponent* bounds = floor->AddComponent<MyComponent>(initializedHealth, myVector);
```

**DependentComponent.h**
```
	class DependentComponent: public IComponent
	{
	public:
		DependentComponent(GameObject& gameObject) : IComponent(gameObject) {}
		~DependentComponent();
	protected:
		virtual void OnAwake() override
		{
			component =  this->GetGameObject().TryGetComponent<PhysicsComponent>();
		}

		virtual void Update(float deltaTime) override
		{
			if (!component)
				return;
			component.IcrementHealth(1.2f * deltaTime);
		}

		MyComponent* component = nullptr;
	};
```
In this sample we make use of the virtual functions available in `IComponent`. `OnAwake` is called when the Component is initilized while `Update` is called every frame. Please not an `IComponent`that is disabled will not have its `Update` function called. To add a component with a Constructor simply add the paramters when calling `AddComponent<T>(p1, ...);` Please note although `GameObject*` must be written when declaring the constructor in your Component file this parameter is not needed to call the function, it is instead added automatically by the `GameObject` itself. 

Finally we can see both `TryGetComponent<T>()` and `GetGameObject()` in use. `TryGetComponent` will return `nullptr` if a component of type `T` is not found on the `GameObject` otherwise it returns the first Component of type `T` added to the object. `GetGameObject` meanwhile returns a pointer to the owning `GameObject`. 

## Methods

### Virtual Functions

#### `OnAwake()`
**Description:** Invoked after the object and components have been instantiated.

---

#### `Update()`
**Description:** Invoked each frame.

**Parameters:**
- `deltaTime` (*float*): Time since last frame
---

#### `LateUpdate()`
**Description:** Invoked each frame after Update.

**Parameters:**
- `deltaTime` (*float*): Time since last frame
---

#### `OnEnable()`
**Description:** Invoked when the Component or owning GameObject is enabled.

---

#### `OnDisable()`
**Description:** Invoked when the Component or owning GameObject is disabled.

---

### Access Functions

#### `GetGameObject()`
**Description:** Gets the owning GameObject of this Component.

**Returns:**
- *GameObject**: A pointer to the owning GameObject of this Component

---

#### `IsEnabled()`
**Description:**  Gets the enabled state of the component.

**Returns:**
- *bool*: the enabled state of the component

---
#### `SetEnabled()`
**Description:** Sets the enabled state of the component.

**Parameters:**
- `enabled` (*bool*): the new enabled state.

---