# Getting Started with JSON Deserialization

## Overview

This guide explains how to create a **JSON deserializer** that converts JSON objects into Java cache objects. By using this pattern, you can ensure consistent parsing, validation, and default values across multiple files and types.

## JSON Structure

Your JSON should be structured in a way that matches the fields of your cache object. For example:

```json
{
  "fieldOne": 123,
  "fieldTwo": "Example",
  "fieldThree": true
}
```

* `fieldOne` – Integer, with default if missing.
* `fieldTwo` – String, with default if missing.
* `fieldThree` – Boolean, with default if missing.

## Implementation

The deserializer is implemented as a static method on your record or class. Here’s a generic example:

```java
import com.google.gson.JsonDeserializer;
import com.google.gson.JsonObject;
import com.google.gson.JsonParseException;
import com.google.gson.JsonElement;
import org.jetbrains.annotations.NotNull;

public record ExampleCache(
        @NotNull Integer fieldOne,
        @NotNull String fieldTwo,
        @NotNull Boolean fieldThree) {

    @NotNull
    public static JsonDeserializer<ExampleCache> deserializer() throws JsonParseException {
        return (json, type, context) -> {
            JsonObject obj = json.getAsJsonObject();

            int fieldOne = GsonHelper.getAsInt(obj, "fieldOne", 0);
            String fieldTwo = GsonHelper.getAsString(obj, "fieldTwo", "Default");
            boolean fieldThree = GsonHelper.getAsBoolean(obj, "fieldThree", false);

            return new ExampleCache(fieldOne, fieldTwo, fieldThree);
        };
    }
}
```

## Registering the Deserializer with Gson

To enable automatic parsing, register your deserializer using **Gson’s `registerTypeAdapter`**:

```java
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;

public class GsonFactory {

    public static final Gson INSTANCE = new GsonBuilder()
            .registerTypeAdapter(ExampleCache.class, ExampleCache.deserializer())
            .create();
}
```

## Example Usage

```java
String json = "{ \"fieldOne\": 42, \"fieldTwo\": \"Hello\", \"fieldThree\": true }";
ExampleCache cache = GsonFactory.INSTANCE.fromJson(json, ExampleCache.class);

System.out.println(cache.fieldOne());   // 42
System.out.println(cache.fieldTwo());   // Hello
System.out.println(cache.fieldThree()); // true
```

---

### Key Points

* Default values are applied if a JSON field is missing.
* The deserializer pattern works with **any record or class**.
* Registering with `Gson.registerTypeAdapter` allows Gson to parse objects automatically.
* This setup ensures **safe, validated deserialization** for all your cache objects.
