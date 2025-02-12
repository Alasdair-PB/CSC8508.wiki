# Overview

The component system allows 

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
	AABBVolume* volume = new AABBVolume(floorSize);

	PhysicsComponent* phys = floor->AddComponent<PhysicsComponent>();
	BoundsComponent* bounds = floor->AddComponent<BoundsComponent>((CollisionVolume*) volume, phys);
```

ipsum 

## Example 2: Constructors & serialized data

