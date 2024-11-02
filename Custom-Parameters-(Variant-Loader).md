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

<h4 align="center"><em>For the steps below is assumed that you have implemented the Variant Loader and have at least 1 Variant for the Entity you want to add Custom Parameters to.</em></h4>

Custom parameters allow you to specify additional data for each entity variant within your JSON configuration file. These parameters can include various data types (e.g., strings, integers, booleans, arrays) to enrich your entity’s configuration.

### Registering Custom Parameters

The following code snippet demonstrates how to register custom parameters for a variant using `ParameterUtils.ParameterBuilder`. This utility helps you define various types of data you wish to associate with each entity variant.

#### Example Parameters

```java
ParameterUtils.ParameterBuilder.forVariant(entityName, this.getVariantName())
        .withParameter("string")
        .withParameter("int")
        .withParameter("bool")
        .withParameter("array")
        .withParameter("somethingRandom")
        .connect();
```

Here’s a breakdown of each line in the example:

* **forVariant(entityName, variantName):** Initializes the parameter builder for a specific variant.
   * **entityName:** The name of the entity for which the variant is being defined.
   * **variantName:** The name of the specific variant for which you’re adding parameters.
* **withParameter("parameterName"):** Adds a custom parameter of the any type.
   * Replace "parameterName" with the parameter name, it automatically recognises if its a String, Int, Bool, Array or Else.
* **connect():** Finalizes and applies the parameter configuration.
    * You can add as many parameters as needed, each representing a specific attribute or behavior of the variant.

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


### Key Points
* **Modular Configuration:** Custom parameters allow modular and reusable configurations for your entity variants.
* **Enhanced Data Storage:** Custom parameters let you store various data types within the JSON configuration, adding flexibility for each variant.
* **Expandability:** This approach makes it easier to expand the parameters as needed, depending on the requirements of your mod or application.


For further information and advanced customization options, refer to the official [Discord community](https://discord.gg/WMpmqMbJsH) where you can seek help, share experiences, and learn from other developers.

--- 