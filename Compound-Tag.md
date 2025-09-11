# CompoundTags

## Overview

Each cache object in Bluelib has dedicated `CompoundTag` utils. `CompoundTag` is Minecraft's core format for storing structured data in NBT (Named Binary Tag). It is used for saving entity data, block data, items, and custom cache objects. By implementing **write and read methods**, each cache can serialize itself to a `CompoundTag` and reconstruct itself later.

This allows:

* Persistent storage of cache objects in **world saves or datapacks**.
* Easy integration with **CODECs** and Minecraft’s data systems.
* Clear separation between **in-memory objects** and **persistent formats**.

---

### Key Points

* `CompoundTag` is the **primary NBT storage format** in Minecraft.
* `writeToNBT` and `readFromNBT` standardize **how your caches persist**.
* Keeping these methods inside the cache ensures **encapsulation and reusability**.
* Works seamlessly with **CODECs**, Gson deserializers, and Minecraft’s data systems.
