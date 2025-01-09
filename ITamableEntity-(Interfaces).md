---

# ITamableEntity

## Overview

The `ITamableEntity` interface in the `software.bluelib.interfaces.entity` package defines behaviors and properties for managing tamable entities. It includes methods for taming, ownership, loyalty, following status, and interaction mechanics for entities that can be tamed or owned by players.

## Key Methods

1. **isTamed(OwnableEntity)**  
   Checks if the provided entity is tamed.  
   ```java
   boolean isTamed = entity.isTamed(ownableEntity);
   ```

2. **isOwnedBy(OwnableEntity, Player)**  
   Checks if a specific player owns the entity by comparing their UUID with the entity's owner UUID.  
   ```java
   boolean isOwner = entity.isOwnedBy(ownableEntity, player);
   ```

3. **getTamingItems(LivingEntity)**  
   Retrieves the taming items associated with the entity.  
   ```java
   List<Item> tamingItems = entity.getTamingItems(livingEntity);
   ```

4. **getSpecificTamingItem(LivingEntity, Item)**  
   Retrieves the specific taming item required for the entity.  
   ```java
   Item specificTamingItem = entity.getSpecificTamingItem(livingEntity, item);
   ```

5. **setTamingItems(LivingEntity, List)**  
   Sets the taming items for the entity.  
   ```java
   entity.setTamingItems(livingEntity, newTamingItems);
   ```

6. **addTamingItem(LivingEntity, Item)**  
   Adds a taming item to the entity.  
   ```java
   entity.addTamingItem(livingEntity, newItem);
   ```

7. **getFollowingStatus(LivingEntity)**  
   Checks if the entity is following its owner.  
   ```java
   boolean isFollowing = entity.getFollowingStatus(livingEntity);
   ```

8. **setFollowingStatus(LivingEntity, boolean)**  
   Sets the following status of the entity.  
   ```java
   entity.setFollowingStatus(livingEntity, true);
   ```

9. **getLoyaltyLevel(LivingEntity)**  
   Retrieves the loyalty level of the entity.  
   ```java
   int loyaltyLevel = entity.getLoyaltyLevel(livingEntity);
   ```

10. **setLoyaltyLevel(LivingEntity, int)**  
    Sets the loyalty level of the entity.  
    ```java
    entity.setLoyaltyLevel(livingEntity, 5);
    ```

## Usage Notes

- **Library Implementation:** The library does not handle anything itself outside of providing code to store and retrieve data.

---