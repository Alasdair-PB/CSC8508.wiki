# Overview

## Description
`INetworkComponent` is an interface that allows `IComponent`s to implement the framework required to send packets over the network. `INetworkComponent` is designed to create custom packet handling unique to the `IComponent`. `SendEventPacket()` and the overridable function: `ReadEventPacket()` provide the foundation to do this. 

# Example code
## Example 1: Sending & reading Event packets

**InputNetworkedComponent.h**
```
struct InputAxisPacket : INetworkPacket
{
	uint32_t axisID = -1;
	float axisValue = 0; 

	InputAxisPacket() {
		type = Component_Event;
		packetSubType = Axis;
		size = sizeof(InputAxisPacket) - sizeof(GamePacket);
	}
};

void UpdateBoundAxis() {
	float axisValue = activeController->GetAxis(binding);
	if (axisValue != lastAxisState[binding]) {
		InputAxisPacket* axisPacket = new InputAxisPacket();
		axisPacket->axisID = binding;
		axisPacket->axisValue = axisValue;

		SendEventPacket(axisPacket);
		lastAxisState[binding] = axisValue;
		delete axisPacket;
	}
}

...
bool ReadEventPacket(INetworkPacket& p) override
{
	if (p.packetSubType == InputTypes::Axis) {
		InputAxisPacket pck = (InputAxisPacket&)p;
		lastAxisState[pck.axisID] = pck.axisValue;
	}
}

virtual std::unordered_set<std::type_index>& GetDerivedTypes() const override {
	static std::unordered_set<std::type_index> types = {
		std::type_index(typeid(IComponent)),				
		std::type_index(typeid(InputComponent)),				
		std::type_index(typeid(INetworkComponent)),

	};
	return types;
}
```

In this sample code we define new a packet struct, `InputAxisPacket`, derived from INetworkPacket to enforce network packets send a Component and owner ID. This new packet is then sent in `UpdateBoundAxis` using the method: `SendEventPacket(INetworkPacket* packet);` defined as part of the base `INetworkComponent`. Finally we override `ReadEventPacket` that allows `InputNetworkComponent` to read and interpret incoming packets. The handling of packets is done automatically in `NetworkGame` so `ReadEventPacket` will not need to be called elsewhere as long as `GetDerivedTypes` has the set derived type of `INetworkComponent`. `InputComponent` is included also to allow it to be included in IComponentBuffer operations in the `ComponentManager`

## Methods
### Operator Functions

#### `bool ReadEventPacket(INetworkPacket& p)`
**Description:** Read Events Packets that correspond to this `IComponent`s Id. Override this function to add custom packet handling for a `IComponent`.

**Parameters:**
- `p` (*INetworkPacket&*): the network packet to read. 

**Returns**
- `bool`: returns `true` if the packets has been successfully read otherwise returns `false`. 

---
#### `int GetObjectID()`
**Description:** Returns the network Id of the `GameObject` that owns/has this `IComponent`.

**Returns**
- `int`: the network Id of the owning `GameObject`

---
#### `int GetComponentID()`
**Description:** Returns the network Id of this Component.

**Returns**
- `int`:  the network Id of this Component.

---
#### `int GetOwnerID()`
**Description:** Returns the network Id of the client that Owns this object.

**Returns**
- `int`: the network Id of the client that Owns this object.

---
#### `bool IsOwner()`
**Description:** Checks if the current client owns this `IComponent`.

**Returns**
- `bool`: returns `true` if the network Id of the Owner of this `IComponent` and the current client's network Id match. otherwise returns `false`.

---

