---

### Integrating BlueLib with Your Minecraft Mod

Adding **BlueLib** to your Minecraft mod is straightforward. Follow the steps below to include BlueLib in your development environment.

---

## Setup Instructions

1. **Add CurseMaven**  
   To access BlueLib on CurseMaven or Modrinth Maven, follow the setup guide provided here: [Curseforge](https://www.cursemaven.com)/[Modrinth](https://support.modrinth.com/en/articles/8801191-modrinth-maven).

2. **Include BlueLib in `build.gradle`**  
   Add BlueLib as a dependency in your mod’s `build.gradle` file. Use the appropriate dependency configuration based on your platform:

### Platform-Specific Setup

<details>
<summary>Curseforge</summary>

<details>
<summary>Common</summary>

```gradle
dependencies {
	implementation "curse.maven:bluelib-common-1132979:CURSEFORGE_FILE_ID"
}
```

</details>

<details>
<summary>NeoForge</summary>

```gradle
dependencies {
	implementation "curse.maven:bluelib-1083303:CURSEFORGE_FILE_ID"
}
```

</details>

<details>
<summary>Fabric</summary>

```gradle
dependencies {
	implementation "curse.maven:bluelib-1083303:CURSEFORGE_FILE_ID"
}
```

</details>

</details>


<details>
<summary>Modrinth</summary>

<details>
<summary>NeoForge</summary>

```gradle
dependencies {
	implementation "maven.modrinth:bluelib:${bluelib_version}"
}
```

</details>

<details>
<summary>Fabric</summary>

```gradle
dependencies {
    modImplementation "maven.modrinth:bluelib:${bluelib_version}"
}
```

</details>

> Don't forget to add the `bluelib_version` variable to `gradle.properties` with the appropriate version.

</details>

---

## MultiLoader Configuration

BlueLib’s functionality is fully contained in the Common Package, making it simpler to integrate. 
* You can use the [common dependency](https://www.curseforge.com/minecraft/mc-mods/bluelib-common/files/all?page=1&pageSize=50) 
* You can use the platform-specific dependency | [Curseforge](https://www.curseforge.com/minecraft/mc-mods/bluelib/files/all?page=1&pageSize=50)/[Modrinth](https://modrinth.com/mod/bluelib/versions).

--- 