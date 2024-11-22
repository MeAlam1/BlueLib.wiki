<h4 align="center"><em>This variant loader has been designed with Geckolib in mind; therefore, using Geckolib is recommended.</em></h4>

---

# Getting Started with the Variant Loader

## Overview

The Variant Loader allows you to register entity textures using a server-side `data` path, enabling users to create datapacks and resource packs to modify variants, `entityData`, and parameters.

## Getting Started

### Registration of Entity Textures

To begin using the Variant Loader, you need to register your JSON path by looping through all specified paths and loading all entities at once. This approach ensures all textures are preloaded, minimizing the likelihood of encountering missing textures during runtime. Here’s a basic implementation:

```java
private static final String BASE_PATH = "variant/entity/";
private static final List<String> ENTITY_NAMES = Arrays.asList("entityOne", "entityTwo"); // Add more entities as needed

public static void loadEntityVariants(MinecraftServer server) {
    for (String entityName : ENTITY_NAMES) {
        String folderPath = BASE_PATH + entityName;
        ReloadEventHandler.registerEntityVariants(folderPath, server, "<modid>", entityName); // Replace <modid> with your mod ID
    }
}
```

The `loadEntityVariants(MinecraftServer server)` method should be called whenever a player joins a world.

<details>
<summary>NeoForge</summary>

```java
private static MinecraftServer server;

@SubscribeEvent
public static void onServerStart(ServerStartingEvent event) {
    BlueLibConstants.SCHEDULER = new ScheduledThreadPoolExecutor(1);
    server = event.getServer();
    <FileName>.loadEntityVariants(server); // Change <FileName> to the actual filename where loadEntityVariants is located.
}
```

</details>

<details>
<summary>Fabric</summary>

```java
private static MinecraftServer server;

public static void onServerStart(MinecraftServer server) {
    BlueLibConstants.SCHEDULER = new ScheduledThreadPoolExecutor(1);
    this.server = server;
    <FileName>.loadEntityVariants(server); // Change <FileName> to the actual filename where loadEntityVariants is located.
}
```

If you're unfamiliar with how to register events in Fabric, refer to the example below; otherwise, you may skip this section.

<details>
<summary>Registering the ServerStarting Event</summary>

```java
@Override
public void onInitialize() {
    ServerLifecycleEvents.SERVER_STARTING.register(<FileName>::onServerStart); // Change <FileName> to the actual filename where onServerStart is located.
}
```

</details>

</details>

## Example

### Resource Structure

When using the Variant Loader, your mod's resource structure should be organized to ensure that textures and JSON files are easily accessible and correctly linked. Below is an example of how your resource directory would be structured using the example code above.

```markdown
src/
└── main/
    └── resources/
        ├── assets/
        |   └── <modid>/
        |       └── textures/
        |           └── entity/
        |               ├── entityOne/
        |               │   └── texture.png
        |               └── entityTwo/
        |                   └── texture.png
        └── data/
            └── <modid>/
                └── variant/
                    └── entity/
                        ├── entityOne/
                        │   ├── VariantOne.json
                        │   └── VariantTwo.json
                        └── entityTwo/
                            ├── VariantOne.json
                            └── VariantTwo.json
```

---

### Key Points

- Modify the `BASE_PATH` and `ENTITY_NAMES` constants as per your mod's requirements.
- Always replace `<modid>` with your actual mod ID when calling the `registerEntityVariants` method.
- Replace `<FileName>` with the actual filename where the respective methods are located.
- Call the `loadEntityVariants` method when a player joins a world to ensure all textures are loaded properly.

By following this guide, you'll be able to effectively register and manage entity textures in your Minecraft mod using the Variant Loader. Happy modding!

---