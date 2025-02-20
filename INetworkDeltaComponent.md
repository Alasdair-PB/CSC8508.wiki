# Overview

## Description
`INetworkDeltaComponent` is an interface that allows `IComponent`s to implement the framework required to send delta packets over the network. `INetworkDeltaComponent` is designed to create custom delta packet handling unique to the `IComponent`. The overridable functions: `WriteDeltaPacket()`, `WriteFullPacket()`, `ReadFullPacket()`, and `ReadDeltaPacket()` provide the foundation to do this. 

# Example code
## Example 1: Sending & reading Event packets

**xyz.h**
```

```

In this sample code we 
## Methods
### Operator Functions

#### `bool ReadDeltaPacket(IDeltaNetworkPacket& p)`
**Description:** Read Events Packets that correspond to this `IComponent`s Id. Override this function to add custom packet handling for a `IComponent`.
**Parameters:**
- `p` (*INetworkPacket&*): the network packet to read. 
**Returns**
- `bool`: returns `true` if the packets has been successfully read otherwise returns `false`. 

---
#### `bool  ReadFullPacket(IFullNetworkPacket& p)`
**Description:** Read Events Packets that correspond to this `IComponent`s Id. Override this function to add custom packet handling for a `IComponent`.
**Parameters:**
- `p` (*INetworkPacket&*): the network packet to read. 
**Returns**
- `bool`: returns `true` if the packets has been successfully read otherwise returns `false`. 

---
#### `vector<GamePacket*> WriteDeltaPacket(bool* deltaFrame, int stateID)`
**Description:** Returns the network Id of the `GameObject` that owns/has this `IComponent`.
**Returns**
- `int`: the network Id of the owning `GameObject`

---
#### `vector<GamePacket*> WriteDeltaPacket(bool* deltaFrame, int stateID)`
**Description:** Returns the network Id of this Component.
**Returns**
- `int`:  the network Id of this Component.

---