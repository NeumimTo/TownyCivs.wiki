### Mechanics ###

In order to register custom mechanic

```java
    @EventHandler
    public void register(RegisterMechanicEvent e) {
        MechanicService ms = TownyCivs.injector.getInstance(MechanicService.class);
        ms.buyReq(...);
        ms.prodMech(...);
        ms.prodReq(...);
        ms.placeReq(...);
    }
```

###### Default mechanics

  - permission
    - requires player permission
    - Location: BuyRequirements, PlaceRequirements
```
  {
    Mechanic: permission
    Value: "townycivs.builds.farms.apple"
  }
```  
  - price
    - Action cost, amount is withdrawn from town bank
    - Location: BuyRequirements, Upkeep
```
  {
    Mechanic: price
    Value: 550
  }
```
  - item
    - item ref
    - Location: Upkeep, Production
```
  {
    Mechanic: item
    Value: {
      Items: [
        {
          Material: "minecraft:shears"
          CustomModelData: 10
        }
      ]
    }
  }
```
  - banned_biomes
    - Action not allowed in biomes
    - Location: PlaceRequirement
```
  {
    Mechanic: banned_biomes
    Value: [
      "minecraft:desert"
    ]
  }
```
   - structure
    - Action requires another structure present in the town
    - Location: PlaceRequirement, PlaceRequirement
```
  {
    Mechanic: structure
    Value: "cactus_farm"
  }
```