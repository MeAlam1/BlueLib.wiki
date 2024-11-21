---

# Customizing Markdown Prefixes and Suffixes  

## Overview  

The `MarkdownParser` in **BlueLib** provides flexibility to modify the formatting syntax for Markdown elements. By changing the prefix and suffix for Markdown styles like **bold**, *italic*, or <ins>underline</ins>, modders can create a unique Markdown experience that better fits their mod’s theme or gameplay style.  

> This feature allows you to replace default syntax like `**bold**` with custom styles, such as `(bold)` or `{bold}`, ensuring compatibility with your preferred formatting conventions.  

---

## Changing Prefixes and Suffixes  

Each Markdown element supports custom prefixes and suffixes, which can be set using the provided methods.  

### Setting a Custom Prefix and Suffix  

To customize the prefix and suffix for a Markdown element, use the following methods:  
```java
[Element].setPrefix(pPrefix);
[Element].setSuffix(pSuffix);
[Element].setPrefixSuffix(pPrefix, pSuffix);
```  

### Example: Customizing Bold Syntax  

By default, **bold** text is written as `**text**`. To change it to `(text)`, use:  
```java
Bold.setPrefix("(");
Bold.setSuffix(")");
```  

After this change, writing `(bold)` will render as **bold** in chat.  

### Example: Customizing Multiple Elements  

You can configure multiple Markdown elements for consistent formatting. For instance, to style *italic* text as `{italic}` and <ins>underline</ins> text as `<underline>`:  
```java
Italic.setPrefix("{");
Italic.setSuffix("}");
Underline.setPrefix("<");
Underline.setSuffix(">");
```  

---

## Key Points  

- **Customizable Syntax**: Replace default Markdown symbols with personalized prefixes and suffixes.  
- **Flexibility**: Apply unique styles to individual Markdown elements.  


---  

**Note**: These settings are applied globally within the `MarkdownParser`, affecting all text processed by the parser. Be mindful of player readability when choosing custom symbols.  

For more tips, join our [Discord community](https://discord.gg/WMpmqMbJsH) or explore the [API Documentation](https://mealam1.github.io/BlueLib/).  

---