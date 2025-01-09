---

# IFlyingEntity

## Overview

The `IFlyingEntity` interface in the `software.bluelib.interfaces.entity` package provides methods for managing the behavior, state, and properties of entities capable of flight. This interface includes functionalities such as checking and updating the flying state, speed multipliers, flight capabilities, cooldowns, and altitude of flying entities, offering a toolkit for implementing flight mechanics in Minecraft entities.

## Key Methods

1. **getFlyingState(LivingEntity)**  
   Retrieves the flying state of the entity.  
   ```java
   boolean isFlying = entity.getFlyingState(livingEntity);
   ```

2. **setFlyingState(LivingEntity, boolean)**  
   Sets the flying state of the entity.  
   ```java
   entity.setFlyingState(livingEntity, true);
   ```

3. **getFlyingSpeedMultiplier(LivingEntity)**  
   Retrieves the speed multiplier for the entity while flying.  
   ```java
   double speedMultiplier = entity.getFlyingSpeedMultiplier(livingEntity);
   ```

4. **setFlyingSpeedMultiplier(LivingEntity, double)**  
   Sets the speed multiplier for the entity while flying.  
   ```java
   entity.setFlyingSpeedMultiplier(livingEntity, 1.5);
   ```

5. **canFly(LivingEntity)**  
   Checks if the entity is capable of flight.  
   ```java
   boolean canFly = entity.canFly(livingEntity);
   ```

6. **canFly(LivingEntity, boolean)**  
   Updates whether the entity can fly.  
   ```java
   entity.canFly(livingEntity, true);
   ```

7. **getFlightCooldown(LivingEntity)**  
   Retrieves the cooldown period between flights.  
   ```java
   int cooldown = entity.getFlightCooldown(livingEntity);
   ```

8. **setFlightCooldown(LivingEntity, int)**  
   Sets the cooldown period between flights.  
   ```java
   entity.setFlightCooldown(livingEntity, 10);
   ```

9. **getAltitude(LivingEntity)**  
   Retrieves the current altitude of the entity.  
   ```java
   int altitude = entity.getAltitude(livingEntity);
   ```

## Usage Notes

- **Library Implementation:** The library does not handle anything itself outside of providing code to store and retrieve data.

---