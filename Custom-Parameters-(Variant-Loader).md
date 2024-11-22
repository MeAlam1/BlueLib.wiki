<h4 align="center"><em>This variant loader has been designed with Geckolib in mind; therefore, using Geckolib is recommended.</em></h4>

---

# Custom Parameters

## Overview
### Steps

1. **Register Your Entity:**
   - Follow the instructions outlined in the [Getting Started](https://github.com/MeAlam1/BlueLib/wiki/Getting-Started-(Variant-Loader)#registration-of-entity-textures) section to register your entity with the Variant Loader.

2. **Create Your Entity:**
   - Follow the instructions outlined in the [Adding Entities](https://github.com/MeAlam1/BlueLib/wiki/Adding-Entities-(Variant-Loader)) section to create your entity. 

3. **Have at least one Variant:**
   - It’s essential to define at least one variant for your entity. Follow the [Adding Variants](https://github.com/MeAlam1/BlueLib/wiki/Adding-Variants-(Variant-Loader)) section for guidance on setting up a variant.
   - Completing these steps is crucial for ensuring that you can add custom parameters to your entity.

## Getting Started

> ***For the steps below is assumed that you have implemented the Variant Loader and have at least 1 Variant for the Entity you want to add Custom Parameters to.***

Custom parameters allow you to specify additional data for each entity variant within your JSON configuration file. These parameters can include various data types (e.g., strings, integers, booleans, arrays) to enrich your entity’s configuration.

### Registering Custom Parameters

The following code snippet demonstrates how to register custom parameters for a variant using `ParameterUtils.ParameterBuilder`. This utility helps you define various types of data you wish to associate with each entity variant.

> **Note:** This method is the same as the one in [Getting Started](https://github.com/MeAlam1/BlueLib/wiki/Getting-Started-(Variant-Loader)#registration-of-entity-textures) and will override the `ENTITY_NAMES` so that can be removed.

#### Example Parameters

```java
    private static final Map<String, List<String>> entityVariants = Map.of(
            "entityOne", List.of("variantOne", "variantTwo", "variantThree", "variantFour"),
            "entityTwo", List.of("variantOne", "variantTwo")
    );

    public static void LoadEntityVariants(MinecraftServer pServer) {
        for (Map.Entry<String, List<String>> entry : entityVariants.entrySet()) {
            String entityName = entry.getKey();
            List<String> variants = entry.getValue();

            String folderPath = basePath + entityName;
            ReloadEventHandler.registerEntityVariants(folderPath, pServer, MOD_ID, entityName);

            for (String variantName : variants) {
                ParameterUtils.ParameterBuilder.forVariant(entityName, variantName)
                        .withParameter("customParameter")
                        .withParameter("int")
                        .withParameter("bool")
                        .withParameter("array")
                        .connect();
            }
        }
    }
```

Here’s a breakdown of each line in the example:

* **forVariant(entityName, variantName):** Initializes the parameter builder for a specific variant.
   * **entityName:** The name of the entity for which the variant is being defined.
   * **variantName:** The name of the specific variant for which you’re adding parameters.
* **withParameter("parameterName"):** Adds a custom parameter of the any type.
   * Replace "parameterName" with the parameter name, it automatically recognises if its a String, Int, Bool, Array or Else.
* **connect():** Finalizes and applies the parameter configuration.
    * You can add as many parameters as needed, each representing a specific attribute or behavior of the variant.

### Key Points:
   * **Dynamic Entity and Variant Support:** expand the map to handle an unlimited number of entities and variants.
   * **Flexible Parameters:** Add as many parameters as needed with withParameter().

### Expanding JSON Configuration Files

After defining custom parameters, you can update your JSON configuration files to include these values. Each entity variant can now hold custom data values associated with your defined parameters.

#### Example Configuration

```json
{
  "entityOne": [
    {
      "variantName": "entityOneTextureOne",
      "string": "customValue1",
      "int": 1,
      "bool": true,
      "array": [
        "inputOne",
        "inputTwo"
      ],
      "somethingRandom": "It Recognises it is a String"
    }
  ]
}
```

* **entityOne:** Refers to the entity name.
* **variantName:** Specifies the name of the variant within this entity.
* **string, int, bool, array:** These fields correspond to the parameters you defined in ParameterBuilder. Each entry under entityOne provides values for these parameters, allowing for customized behaviors or properties.

> **Note:** Due to JSON limitations, all values are stored as strings, and arrays are represented as comma-separated strings. Parsing is recommended to convert them back to their original types when used.

## Using the Custom Parameters

<details>
<summary>Without Parsing</summary>

Since all values in the JSON configuration are stored as strings, you can check for each parameter using an .equals:

```java
if (Objects.equals(ParameterUtils.getParameter(this.getVariantName(), "bool"), "true")) {
    BaseLogger.log(BaseLogLevel.INFO, "The Boolean in the Custom Parameter of this Variant is true!");
}
```

</details>

<details>
<summary>With Parsing</summary>

Since all values in the JSON configuration are stored as strings, you may want to convert each parameter to its intended type within your code.
Here’s an example showing how to parse parameters from strings to their respective data types:

```java
String variantName = this.getVariantName();

// Retrieve parameters
String stringParam = ParameterUtils.getParameter(variantName, "string");
int intParam = Integer.parseInt(ParameterUtils.getParameter(variantName, "int"));
boolean boolParam = Boolean.parseBoolean(ParameterUtils.getParameter(variantName, "bool"));
String[] arrayParam = ParameterUtils.getParameter(variantName, "array").split(",");

// Example usage
if (boolParam) {
    BaseLogger.log(BaseLogLevel.INFO, "The Boolean in the Custom Parameter of this Variant is true!");
}
BaseLogger.log(BaseLogLevel.INFO, "Integer value: " + intParam);
BaseLogger.log(BaseLogLevel.INFO, "Array values: " + Arrays.toString(arrayParam));
```

</details>

### Key Points
* **Modular Configuration:** Custom parameters allow modular and reusable configurations for your entity variants.
* **Enhanced Data Storage:** Custom parameters let you store various data types within the JSON configuration, adding flexibility for each variant.
* **Expandability:** This approach makes it easier to expand the parameters as needed, depending on the requirements of your mod or application.


For further information and advanced customization options, refer to the official [Discord community](https://discord.gg/WMpmqMbJsH) where you can seek help, share experiences, and learn from other developers. You may also refer to our [API Documentation](https://mealam1.github.io/BlueLib/).

--- 