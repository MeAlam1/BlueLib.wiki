---

# Getting Started with Markdown 

## Overview  

The `MarkdownParser` in **BlueLib** introduces support for Markdown formatting in Minecraft, allowing for enhanced text styling options such as **bold**, *italic*, ~~strikethrough~~, <ins>underline</ins>, [hyperlink](https://github.com/MeAlam1/BlueLib/wiki), spoiler, color and gradiants. By default, Markdown support is enabled, providing modders and users a seamless way to integrate formatted text into their Minecraft mods or experiences.  

This feature ensures flexibility with options to disable Markdown entirely, disable specific elements, or even escape Markdown formatting in specific instances using a **backslash (`\`)**.  

> Due to github not supporting spoilers, we are unable to showcase it here in the documentation. But in Minecraft, using the Spoiler Markdown, the text will get obfuscated using Minecraft Obfuscated system.

## Features  

### Supported Markdown Elements  

As of the most recent version, the following Markdown elements are supported:  

- **Bold**: `**text**`  
- *Italic*: `*text*`  
- ~~Strikethrough~~: `~~text~~`  
- <ins>Underline</ins>: `__text__`  
- [hyperlink](https://github.com/MeAlam1/BlueLib/wiki): `[text](link)`
- ||spoiler||: `||text||`
- -#123456-(text): `-#color-(text)`
- -#123456,#654321,#987654-(text): `-#color1,#color2,#color3-(text)` (Extendable)

---

## Escaping Markdown  

If you need to cancel out Markdown formatting for specific text, you can use a **backslash (`\`)** before the Markdown prefix. This is useful when you want to display the raw syntax instead of applying the style.  

### Example  

To show `**text**` as plain text in chat instead of rendering it as **text**, write:  
```
\**text**
```  
This will display the exact string `**text**` in chat.  

Similarly, to escape each element:
- For **bold**: `\**text**`    
- For *italic*: `\*text*`  
- For ~~strikethrough~~: `\~~text~~`  
- For <ins>underline</ins>: `\__text__`  
- For [hyperlink](https://github.com/MeAlam1/BlueLib/wiki): `\[text](link)`
- ||spoiler||: `\||text||`
- -#123456-(text): `\-#color-(text)`
- -#123456,#654321,#987654-(text): `\-#color1,#color2,#color3-(text)`

---

## Disabling Markdown  

Markdown can be toggled either globally or for individual elements:  

### Disabling Markdown Globally  

To disable Markdown entirely, use:  
```java
MarkdownParser.disableMarkdown();
```  

### Disabling Specific Markdown Elements  

To disable specific Markdown elements, use the following methods:  
```java
MarkdownParser.disableMarkdownFor.Bold();
MarkdownParser.disableMarkdownFor.Italic();
MarkdownParser.disableMarkdownFor.Underline();
MarkdownParser.disableMarkdownFor.Strikethrough();
MarkdownParser.disableMarkdownFor.Hyperlink();
MarkdownParser.disableMarkdownFor.Spoiler();
MarkdownParser.disableMarkdownFor.Color(); // Disables Gradiants and Color at the same time, since they use the same parser.
```  

You can also combine these for greater control. For example, to disable both **bold** and *italic*, use:  
```java
MarkdownParser.disableMarkdownFor.Bold().Italic();
```  

---

## Key Points  

- **Seamless Integration**: Add Markdown text styling to Minecraft chat.  
- **Flexible Controls**: Enable or disable Markdown globally or on a per-element basis.  
- **Escape Markdown**: Use a backslash (`\`) to prevent Markdown formatting on specific text.  
 
---

**Note**: The `MarkdownParser` is designed specifically for Minecraft chat use, enhancing the way text appears during gameplay. It’s a perfect fit for creating immersive and visually appealing chat interactions within the game.  

For further information and advanced customization options, refer to the official [Discord community](https://discord.gg/WMpmqMbJsH) where you can seek help, share experiences, and learn from other developers. You may also refer to our [API Documentation](https://mealam1.github.io/BlueLib/).

---