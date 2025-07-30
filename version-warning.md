# Version Snapshot/Alpha Warning

## Overview

BlueLib provides a built-in system to display a **version warning screen** when your mod is running an **unstable**, **alpha**, or **snapshot** version. This helps inform players that they may encounter bugs or instability in the current build.

This system is customizable and localized through your mod’s language files.

---

## How to Use

To enable the version warning, you need to implement the `BuildDetails` interface from the `software.bluelib` package.

### Step-by-Step

#### 1. Implement `BuildDetails`

Create a class that implements:

```java
software.bluelib.BuildDetails
```
<p>Your implementation should return your mod's version, build status, and other details BlueLib uses to determine if a warning should be shown.</p>
<h4>2. Register via Service Loader</h4>
<p>Create a service loader file in the following location:</p>
<pre><code>resources/META-INF/services/software.bluelib.BuildDetails
</code></pre>
<p>Inside this file, put the fully qualified class name of your <code inline="">BuildDetails</code> implementation. For example:</p>
<pre><code>com.example.mymod.MyModBuildDetails
</code></pre>
<p>This tells BlueLib which class provides the build information at runtime.</p>
<hr>
<h2>Language Customization</h2>
<p>You can override the default text shown in the version warning by providing the following language keys in your mod’s <code inline="">.lang</code> or <code inline="">.json</code> language file:</p>
<pre><code>yourmodid.version.warning.title=This is a snapshot!
yourmodid.version.warning.description=You are running a development version which may be unstable.
yourmodid.version.warning.dont_show_again=Don't show again
yourmodid.version.warning.dont_show_again_tip=Disables this warning for future launches.
</code></pre>

Key | Description
-- | --
yourmodid.version.warning.title | The title of the warning screen
yourmodid.version.warning.description | Message explaining that the version is unstable
yourmodid.version.warning.dont_show_again | Label for the "Don't show again" checkbox
yourmodid.version.warning.dont_show_again_tip | Tooltip shown when hovering over the checkbox


<p>If these keys are not provided, BlueLib will fall back to default messages defined in the library’s internal language file.</p>
<hr>
<h2>Key Points</h2>
<ul>
<li>
<p>Displays a warning screen for snapshot/alpha builds</p>
</li>
<li>
<p>Logic is defined by implementing <code inline="">BuildDetails</code></p>
</li>
<li>
<p>Uses Java Service Loader system for registration</p>
</li>
<li>
<p>Fully localizable using standard language keys</p>
</li>
<li>
<p>Defaults to BlueLib language if no override is found</p>
</li>
</ul>
<hr>
<p>For help with implementation, reach out in the <a href="https://discord.gg/WMpmqMbJsH">official Discord community</a>.</p>
<pre><code>
--- 

Let me know if you’d like this split into multiple pages or embedded into your Docusaurus structure.
</code></pre></body></html><!--EndFragment-->
</body>
</html>Sure! Here's the full content in a plain `.md` format—no HTML, only pure Markdown. You can save this as a file like `version-warning.md`.

---

````markdown
# Version Snapshot/Alpha Warning

## Overview

BlueLib provides a built-in system to display a **version warning screen** when your mod is running an **unstable**, **alpha**, or **snapshot** version. This helps inform players that they may encounter bugs or instability in the current build.

This system is customizable and localized through your mod’s language files.

---

## How to Use

To enable the version warning, you need to implement the `BuildDetails` interface from the `software.bluelib` package.

### Step-by-Step

#### 1. Implement `BuildDetails`

Create a class that implements:

```java
software.bluelib.BuildDetails
````

Your implementation should return your mod's version, build status, and other details BlueLib uses to determine if a warning should be shown.

#### 2. Register via Service Loader

Create a service loader file in the following location:

```
resources/META-INF/services/software.bluelib.BuildDetails
```

Inside this file, put the fully qualified class name of your `BuildDetails` implementation. For example:

```
com.example.mymod.MyModBuildDetails
```

This tells BlueLib which class provides the build information at runtime.

---

## Language Customization

You can override the default text shown in the version warning by providing the following language keys in your mod’s `.lang` or `.json` language file:

```
yourmodid.version.warning.title=This is a snapshot!
yourmodid.version.warning.description=You are running a development version which may be unstable.
yourmodid.version.warning.dont_show_again=Don't show again
yourmodid.version.warning.dont_show_again_tip=Disables this warning for future launches.
```

| Key                                             | Description                                     |
| ----------------------------------------------- | ----------------------------------------------- |
| `yourmodid.version.warning.title`               | The title of the warning screen                 |
| `yourmodid.version.warning.description`         | Message explaining that the version is unstable |
| `yourmodid.version.warning.dont_show_again`     | Label for the "Don't show again" checkbox       |
| `yourmodid.version.warning.dont_show_again_tip` | Tooltip shown when hovering over the checkbox   |

If these keys are not provided, BlueLib will fall back to default messages defined in the library’s internal language file.

---

## Key Points

* Displays a warning screen for snapshot/alpha builds
* Logic is defined by implementing `BuildDetails`
* Uses Java Service Loader system for registration
* Fully localizable using standard language keys
* Defaults to BlueLib language if no override is found

---

For help with implementation, reach out in the [[official Discord community](https://discord.gg/WMpmqMbJsH)](https://discord.gg/WMpmqMbJsH).

