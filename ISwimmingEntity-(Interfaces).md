---

# ISwimmingEntity

## Overview

The `ISwimmingEntity` interface in the `software.bluelib.interfaces.entity` package defines methods for managing swimming-related behaviors and properties of entities in the BlueLib library.

## Key Methods

1. **getSwimmingState(LivingEntity)**  
   Checks if the specified entity is currently swimming.
   ```java
   boolean isSwimming = swimmingEntity.getSwimmingState(entity);
   ```

2. **setSwimmingState(LivingEntity, boolean)**  
   Updates the swimming state of the specified entity.
   ```java
   swimmingEntity.setSwimmingState(entity, true);
   ```

3. **getSwimmingSpeedMultiplier(LivingEntity)**  
   Retrieves the swimming speed multiplier of the specified entity.
   ```java
   double speedMultiplier = swimmingEntity.getSwimmingSpeedMultiplier(entity);
   ```

4. **setSwimmingSpeedMultiplier(LivingEntity, double)**  
   Updates the swimming speed multiplier for the specified entity.
   ```java
   swimmingEntity.setSwimmingSpeedMultiplier(entity, 1.5);
   ```

5. **canSwim(LivingEntity)**  
   Checks if the entity is capable of swimming.
   ```java
   boolean canSwim = swimmingEntity.canSwim(entity);
   ```

6. **setSwimmingState(LivingEntity, boolean)**  
   Sets whether the entity can swim.
   ```java
   swimmingEntity.canSwim(entity, true);
   ```

7. **getSwimmingCooldown(LivingEntity)**  
   Retrieves the cooldown period for the entity's swimming behavior.
   ```java
   int swimCooldown = swimmingEntity.getSwimmingCooldown(entity);
   ```

8. **setSwimmingCooldown(LivingEntity, int)**  
   Updates the cooldown period for the entity's swimming behavior.
   ```java
   swimmingEntity.setSwimmingCooldown(entity, 10);
   ```

9. **getDepth(LivingEntity)**  
   Retrieves the current depth (Y-coordinate) of the specified entity.
   ```java
   int depth = swimmingEntity.getDepth(entity);
   ```

## Usage Notes

- **Library Implementation:** The library does not handle anything itself outside of providing code to store and retrieve data.

---