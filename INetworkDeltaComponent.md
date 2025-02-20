# Overview

## Description
`INetworkDeltaComponent` is an interface that allows `IComponent`s to implement the framework required to send delta packets over the network. `INetworkDeltaComponent` is designed to create custom delta packet handling unique to the `IComponent`. The overridable functions: `WriteDeltaPacket()`, `WriteFullPacket()`, `ReadFullPacket()`, and `ReadDeltaPacket()` provide the foundation to do this. 

# Example code
## Example 1: Sending & reading Event packets

**TransformNetworkComponent.h**
```
virtual std::unordered_set<std::type_index>& GetDerivedTypes() const override {
	static std::unordered_set<std::type_index> types = {
		std::type_index(typeid(IComponent)),				
		std::type_index(typeid(INetworkComponent)),
		std::type_index(typeid(INetworkDeltaComponent))
	};
	return types;
}

vector<GamePacket*> WriteDeltaPacket(bool* deltaFrame, int stateID) override 
{ 
	vector<GamePacket*> packets;
	DeltaPacket* dp = new DeltaPacket();
	TransformNetworkState state;
	if (!GetNetworkState(stateID, &state)) return packets;
	...
	dp->pos[0] = (char)currentPos.x;
	...
	dp->fullID = stateID;
	SetPacketOwnership(dp);
	packets.push_back(dp);
	return packets;
}

vector<GamePacket*> WriteFullPacket() override
{ 
	vector<GamePacket*> packets;
	FullPacket* fp = new FullPacket();
	fp->fullState.position = myObject.GetTransform().GetPosition();
	...
	SetPacketOwnership(fp);
	packets.push_back(fp);
	return packets;
}

bool ReadDeltaPacket(IDeltaNetworkPacket& idp) override 
{
	DeltaPacket p = ((DeltaPacket&)idp);
	TransformNetworkState* lastTransformFullState = static_cast<TransformNetworkState*>(lastFullState);
	Vector3 fullPos = lastTransformFullState->position; 
	...
	if (!lastTransformFullState) return false;
	fullPos.x += p.pos[0];
	...
	GetGameObject().GetTransform().SetPosition(fullPos);
	...
	return true;
}

bool ReadFullPacket(IFullNetworkPacket& ifp) override
{
	FullPacket p = ((FullPacket&) ifp);
	((TransformNetworkState*)lastFullState)->orientation = p.fullState.orientation;
	...
	TransformNetworkState* lastTransformFullState = static_cast<TransformNetworkState*>(lastFullState);
	if (!lastTransformFullState) return false;
	myObject.GetTransform().SetPosition(lastTransformFullState->position);
	...
	stateHistory.emplace_back(lastFullState);
	return true;
}

class TransformNetworkState : public INetworkState { public:
	TransformNetworkState(): position(0,0,0), orientation(0.0,0.0,0.0,0.0) {}
	~TransformNetworkState() = default; Vector3 position; Quaternion orientation;
};

struct FullPacket : public IFullNetworkPacket {
	TransformNetworkState fullState;
	FullPacket() { type = Full_State; size = sizeof(FullPacket) - sizeof(GamePacket);}
};

struct DeltaPacket : public IDeltaNetworkPacket {
	char	pos[3];
	char	orientation[4];
	DeltaPacket() { type = Delta_State; size = sizeof(DeltaPacket) - sizeof(GamePacket);}
};
```

In this sample code we override the `ReadDeltaPacket`, `ReadFullPacket`, `WriteDeltaPacket`, and `WriteFullPacket` methods. We also define new packets: `FullPacket` and `DeltaPacket` unique to this `IComponent` so we can send the correct data for this `IComponent`. The derived `INetworkState`: `TransformNetworkState` also exists to store the correct state history for this particular `IComponent`. To be included in Buffer operations on `INetworkDeltaComponents` `GetDerivedTypes` must be overridden to include `typeid(INetworkDeltaComponent)` and `typeid(INetworkComponent)`. `SetPacketOwnership(dp);` is a function included in the class `INetworkDeltaComponent` derived from: `INetworkComponent`. This function allows the ComponentId and OwnerId to be set without needing to rewrite it here. (This may be changed to be automatic in the future).

## Methods
### Operator Functions

#### `bool ReadDeltaPacket(IDeltaNetworkPacket& p)`
**Description:** Read Delta Packets that correspond to this `IComponent`s Id. Override this function to add custom packet handling for a `IComponent`.
**Parameters:**
- `p` (*INetworkPacket&*): the network packet to read. 

**Returns**
- `bool`: returns `true` if the packets has been successfully read otherwise returns `false`. 

---
#### `bool  ReadFullPacket(IFullNetworkPacket& p)`
**Description:** Read Full Packets that correspond to this `IComponent`s Id. Override this function to add custom packet handling for a `IComponent`.
**Parameters:**
- `p` (*INetworkPacket&*): the network packet to read. 

**Returns**
- `bool`: returns `true` if the packets has been successfully read otherwise returns `false`. 

---
#### `vector<GamePacket*> WriteFullPacket()`
**Description:** Writes the Full Packets to communicate Full Changes over the network. Override this function to add custom packet writing for a `IComponent`.

**Returns**
- `vector<GamePacket*>`: a list of `GamePackets` to send over the network.
---
#### `vector<GamePacket*> WriteDeltaPacket(bool* deltaFrame, int stateID)`
**Description:** Writes the Delt aPackets to communicate Delta Changes over the network. Override this function to add custom packet writing for a `IComponent`.

**Parameters:**
- `stateID` (*int*): the state Id of the packet to write. Used to compare against state History. 
- `deltaFrame` (*bool* deltaFrame*): a pointer to the deltaFrame bool to tell the `INetworkDeltaComponent` interface whether the `Delta` packet creation has succeeded. 

**Returns**
- `vector<GamePacket*>`: a list of `GamePackets` to send over the network.

---