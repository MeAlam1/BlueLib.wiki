# Getting Started with Client to Server (C2S) Packets

This guide explains how to implement **Client to Server (C2S)** packets using BlueLib's networking system. These packets are sent from the Minecraft client to the server and are used to notify the server of client-side actions or data.

---

## Packet Class Structure

Each C2S packet must:

* Implement `NetworkPacket<T>`.
* Have a unique `ResourceLocation ID`.
* Encode and decode its data using `RegistryFriendlyByteBuf`.
* Be handled by a corresponding class in the `net.serverhandling` package.

### Example Packet

```java
import net.minecraft.network.RegistryFriendlyByteBuf;
import net.minecraft.resources.ResourceLocation;
import software.bluelib.api.net.NetworkPacket;

/**
 * Handler: TestPacketHandler
 */
public record TestPacket(boolean value) implements NetworkPacket<TestPacket> {
    public static final ResourceLocation ID = ResourceLocation.fromNamespaceAndPath(MODID, "test_packet");

    @Override
    public void encode(RegistryFriendlyByteBuf buffer) {
        buffer.writeBoolean(value);
    }

    public static TestPacket decode(RegistryFriendlyByteBuf buffer) {
        return new TestPacket(buffer.readBoolean());
    }

    @Override
    public ResourceLocation getId() {
        return ID;
    }
}
```

---

## Packet Handler Structure

Each C2S packet must be paired with a handler that:

* Implements `ServerNetworkPacketHandler<T>`.
* Processes the packet on the server using `MinecraftServer` and the `ServerPlayer` who sent it.

### Example Handler

```java
import net.minecraft.network.chat.Component;
import net.minecraft.server.MinecraftServer;
import net.minecraft.server.level.ServerPlayer;
import software.bluelib.api.net.ServerNetworkPacketHandler;
import software.bluelib.api.utils.logging.BaseLogLevel;
import software.bluelib.api.utils.logging.BaseLogger;

public class TestPacketHandler implements ServerNetworkPacketHandler<TestPacket> {

    @Override
    public void handle(TestPacket pPacket, MinecraftServer pServer, ServerPlayer pPlayer) {
        BaseLogger.log(BaseLogLevel.ERROR, Component.literal("Received TestPacket: " + pPacket.value()));
    }
}
```

---

## Registering the Packet

Once your packet and handler are created, register them in your own implementation of `NetworkRegistry.getC2SPacketInfoList()`:

```java
list.add(new PacketRegisterInfo<>(TestPacket.ID, TestPacket::decode, new TestPacketHandler()));
```

---

## Summary

* Create your packet in `net.messages.server`.
* Write a handler in `net.serverhandling` that matches the packet type.
* Register the packet in your `getC2SPacketInfoList()` method.

This setup ensures your packet will be properly sent from the client and handled on the server, For further information, refer to the official [Discord](https://discord.gg/WMpmqMbJsH)