# Getting Started with the Variant Loader

## Introduction

Welcome to the Variant Loader! This guide will help you understand how to register entity textures and utilize the loader effectively in your mods. The Variant Loader is designed to simplify the process of managing entity textures and custom `entityData` and/or parameters.

## Overview

The Variant Loader allows you to register entity textures using the server sided `data` path, this will ensure that people can create datapacks/resourcepacks modifying the variants and its `entityData` and/or parameters

## Getting Started

### Registration of Entity Textures

To begin using the Variant Loader, you need to register your json path. This can be accomplished by looping through all specified paths and load all entities at once. This method ensures that all textures are preloaded, reducing the likelihood of encountering missing textures during runtime. Here’s a basic example of how to implement this:

```java
    private static final String basePath = "variant/entity/"; // You may modify the basePath however you like
    private static final List<String> entityNames = Arrays.asList("entityOne", "entityTwo"); // Add more when needed

    public static void LoadEntityVariants(MinecraftServer pServer) {
        for (String entityName : entityNames) {
            String folderPath = basePath + entityName;
            ReloadEventHandler.registerEntityVariants(folderPath, pServer, <modid>, entityName); // dont forget to change <modid> to your modid
        }
    }
```

the `LoadEntityVariants(MinecraftServer pServer)` should be called whenever you join a world.

<details>
<summary>NeoForge</summary>

```java
    private static MinecraftServer server;
    @SubscribeEvent
    public static void onServerStart(ServerStartingEvent pEvent) {
        BlueLibConstants.SCHEDULER = new ScheduledThreadPoolExecutor(1);
        server = pEvent.getServer();
        ReloadHandler.LoadEntityVariants(server);
    }
```

</details>

<details>
<summary>Fabric</summary>

```java
    private static MinecraftServer server;
    public static void onServerStart(MinecraftServer pServer) {
        BlueLibConstants.SCHEDULER = new ScheduledThreadPoolExecutor(1);
        server = pServer;
        ReloadHandler.LoadEntityVariants(server);
    }
```

</details>