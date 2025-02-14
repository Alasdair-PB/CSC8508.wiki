# Audio Engine Class

The Audio Engine is fairly basic in purpose. It acts as the interface with the FMOD API, and is mainly interacted with by the Audio Components.
The Engine is a singleton class meaning each audio component can automatically reference it and can easily be instantiated at game start.

**You will rarely interact with this class.**