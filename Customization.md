### Adding Custom Fuel Types

There is already a compatibility with ` forge:biodiesel `, ` forge:diesel `, ` forge:fuel `, ` forge:gasoline `, ` forge:plantoil ` and ` forge:ethanol `, but you can add your own fuel types with a tag:
` createdieselgenerators:diesel_engine_fuel_[slow/fast]_[strong/weak]_[slow/fast]_burn `

**Examples**
- Fast, Weak Fuel with Fast Burn ` createdieselgenerators:diesel_engine_fuel_fast_weak_fast_burn `
- Slow, Strong Fuel with Slow Burn ` createdieselgenerators:diesel_engine_fuel_slow_strong_slow_burn `

### Adding Custom Lighter Skins

There are already some skins in the base mod, but you can add a skin in these few steps.

**1. Create a texture pack**

**2. Create ` lighter_skins.json ` in your namespace ( example: assets/createdieselgenerators/lighter_skins.json )**

This file should contain a JSON array like this:
```json
[
  {
    "name": "pizza",
    "id": "pizza_skin"
  },
  {
    "name": "pizza lighter",
    "id": "pizza_skin"
  }
]
```
` name ` property should contain the name that a lighter should have.

` id ` property should contain the id of the lighter.

**3. Create your lighter models**

These models should be located in ` assets/createdieselgenerators/models/item/lighter `, their name must be ` <skin-id>.json `, ` <skin-id>_open.json ` or ` <skin-id>_ignited.json `

**4. Load your texture pack**

You should see your skins after renaming the lighter