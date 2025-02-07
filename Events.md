# Overview
The events system allows communication between all parts of the source code by essentially broadcasting an "event". This event object instance then contains all the relevant data.

# Priorities

When you register an event, you can select a priority. The priorities are: `EARLY`, `DEFAULT`, `LATE`, `MONITOR`. This allows listeners to have their `OnEvent()` functions called before others.

This feature exists for when listeners may want to write to events. There's an example of this in the CancellableEvent example below.

# Example code
## Example 1: Basic events
**ChatEvent.h**
```
class ChatEvent : public Event
{
public:
    ChatEvent(string& message) { this->message = message; }

    string GetMessage() { return message; }

protected:
    string message;
};
```

**ChatBox.h**
```
class ChatBox : public EventListener<ChatEvent>
{
public:
    void OnEvent(ChatEvent* e) override;
};
```

**main.cpp**
```
int main()
{
    // Start-up logic
    auto* chatBox = new ChatBox();
    EventManager::RegisterListener<ChatEvent>(chatBox, MONITOR);

    // As player attempts to send the message "msg"
    auto e = ChatEvent(msg);
    EventManager::Call(&e);
}
```

In the start-up logic, we're registering the listener to the event `ChatEvent` in the manager. From now until it's unregistered (or the program ends), anytime a ChatEvent is called, ChatBox will have its `OnEvent(ChatEvent*)` function called. We register it with priority MONITOR because we're not writing to this event, just reading.

When a player attempts to send a message, we create a new instance of `ChatEvent` and fill it with the relevant data; in this case, just the message. Then we call it using the EventManager, which then calls all the listeners' `OnEvent(ChatEvent*)` functions.

In the actual project, we might benefit from including info like which player sent the message, what time they sent it, where they were in world-space when they sent it etc. Since we're only passing a pointer as the argument, we can have as much data as we want in the event with no impact on performance.

## Example 2: Writing to events

In example 1, we're only reading an event's data. However, we can also write to events to tell other listeners more information about the event. Think of it like someone pushing a trolley along a train. Having a look's useful, but you can also leave things on it for people further down the line. In this example, we use a CancellableEvent to have an earlier listener cancel the event so later events know to ignore it.

**TeleportEvent.h**
```
class TeleportEvent : public CancellableEvent
{
public:
    TeleportEvent(GameObject* teleporter, Vector3 origin, Vector3 destination) {
        this->teleporter = teleporter;
        this->origin = origin;
        this->destination = destination;
    }

    GameObject* GetTeleporter() { return teleporter; }
    Vector3 GetOrigin() { return origin; }
    Vector3 GetDestination() { return destination; }

protected:
    GameObject* teleporter;
    Vector3 origin;
    Vector3 destination;
};
```

**MapManager.h**
```
class MapManager : public EventListener<TeleportEvent>
{
protected:
    bool IsOutOfBounds(Transform& transform);

public:
    void OnEvent(TeleportEvent* e) override {
        if (IsOutOfBounds(e->GetTeleporter()->GetTransform())) {
            e->SetCancelled(true);
        }
    }
};
```

**main.cpp**
```
int main()
{
    // Start-up logic
    auto* mapManager = new MapManager();
    EventManager::RegisterListener<TeleportEvent>(mapManager, EARLY);

    // As player attempts to teleport
    auto e = TeleportEvent(player, player->GetTransform().GetPosition(), targetPos);
    EventManager::Call(&e);
    if (!e->IsCancelled()) {
        player->GetTransform().SetPosition(targetPos);
    }
}
```

In the start-up logic, we're registering the MapManager as an EARLY listener. This means it'll be called before any DEFAULT, LATE or MONITOR listeners. This means that the listeners that need to react to the event (which will have been registered as MONITOR ideally) will know 100% whether the event has been cancelled or not. They just need to add the line `if (e->IsCancelled()) return;` at the top of their `OnEvent()` definition.

Then, when the player attempts to teleport, we still create the event and call it the same way. HOWEVER, we only act on the event AFTER it's been called. As shown above, this allows us to check if any listener has cancelled it. If it has been cancelled, then we need to not run the code as the action hasn't happened. However, if it wasn't cancelled, it teleports the player as intended (in this case, by setting its transform's position).

CancellableEvents work more efficiently with the idea that the majority WON'T be cancelled. Ideally, any standard checks should be performed before the event handling. The event cancelling technique is mostly in case some seemingly-unrelated class needs to cancel it, it's sort of a last resort.