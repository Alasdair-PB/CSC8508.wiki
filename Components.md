# Overview

The component system allows 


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
In this sample code we create a new Component inheriting the IComponent interface. This Component is then attatched to the GameObject: floor. Physics components are iterated automatically using the Physics System so in the next example we'll look at updating and accessing Components with constructors. 

ipsum 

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
In this sample we make use of the virtual functions available in IComponents. OnAwake is called when the Component is initilized while Update is called every frame. To add a component with a Constructor simply add the paramters when calling AddComponent<T>(p1, ...); Please note although GameObject* must be written when declaring the constructor in your Component file this parameter is not needed to call the function, it is instead added automatically by the GameObject itself. 

Finally we can see both TryGetComponent<T>() and GetGameObject() in use. TryGetComponent will return nullptr if a component is not found on the GameObject otherwise returns the first Component of type T added to the object. GetGameObject meanwhile returns a pointer to the owning GameObject. 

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