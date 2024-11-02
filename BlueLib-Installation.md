---

### Integrating BlueLib with Your Minecraft Mod

Adding **BlueLib** to your Minecraft mod is straightforward. Follow the steps below to include BlueLib in your development environment.

---

## Setup Instructions

1. **Add CurseMaven**  
   To access BlueLib on CurseMaven, follow the setup guide provided [here](https://www.cursemaven.com).

2. **Include BlueLib in `build.gradle`**  
   Add BlueLib as a dependency in your mod’s `build.gradle` file. Use the appropriate dependency configuration based on your platform:

### Platform-Specific Setup

<details>
<summary>NeoForge</summary>

```gradle
TBA
```

</details>

<details>
<summary>Fabric</summary>

```gradle
TBA
```

</details>

---

## MultiLoader Configuration

### Minecraft 1.20
BlueLib does not include a unified package for MultiLoader support. To use BlueLib in a MultiLoader setup, add the **NeoForge** or **Fabric** package to your common dependencies based on your primary development platform.

### Minecraft 1.21
BlueLib’s functionality is fully contained in the Common Package, making it simpler to integrate. 
* You can use the [common dependency](https://www.curseforge.com/minecraft/mc-mods/bluelib-common/files/all?page=1&pageSize=50) 
* You can use the [platform-specific dependency](https://www.curseforge.com/minecraft/mc-mods/bluelib/files/all?page=1&pageSize=50).

## API Documentation
For detailed information on implementing the library and utilizing its features, please refer to our [API Documentation](https://mealam1.github.io/BlueLib/).

--- 