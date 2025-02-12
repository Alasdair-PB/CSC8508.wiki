# Overview

The component system allows 

## Methods

### `method_name(param1, param2)`
**Description:** Explain what the method does.

**Parameters:**
- `param1` (*type*): Description of param1.
- `param2` (*type*): Description of param2.

**Returns:**
- *ReturnType*: Description of the return value.

---

# Network Components
ipsum...


# Example code
## Example 1: Basic components

**PhysicsComponent.h**
```
	class PhysicsComponent : public IComponent
	{
	public:
		PhysicsComponent(GameObject& gameObject);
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

ipsum 

## Example 2: Constructors & serialized data

# Example code
## Example 1: Basic components

**PhysicsComponent.h**
```
	class PhysicsComponent : public IComponent
	{
	public:
		PhysicsComponent(GameObject& gameObject);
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
	AABBVolume* volume = new AABBVolume(floorSize);

	PhysicsComponent* phys = floor->AddComponent<PhysicsComponent>();
	BoundsComponent* bounds = floor->AddComponent<BoundsComponent>((CollisionVolume*) volume, phys);
```

ipsum
