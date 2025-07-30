### KubeJS compat

To see the KubeJS compat docs, go [here](https://github.com/george8188625/Create-Diesel-Generators/wiki/KubeJS-Compat)

### Adding Custom Fuel Types


> **Note**
>
> That system is only supported from version ` 1.2e `


There is already a compatibility with most fuels that use forge tags, but you can add your own fuel types

**1. Create a data pack**

**2. Add a `data/<namespace>/diesel_engine_fuel_types` ( versions `1.2e` - `1.3.2` ) or `data/<namespace>/createdieselgenerators/fuel_type` ( versions `1.3.3+` ) directory**

> **Note**
>
> after 1.3.3, the directory that the fuels are in isn't `data/createdieselgenerators/fuel_type`, it is `data/<namespace>/createdieselgenerators/fuel_type`. for example: `data/createdieselgenerators/createdieselgenerators/fuel_type` or `data/examplepack/createdieselgenerators/fuel_type`

**3. Add a JSON file that looks like this**

**versions** `1.3.3+`:
```json
{
  "fluid": "#forge:diesel",
  "normal": {
    "speed": 96.0,
    "strength": 6144.0,
    "burn_rate": 0.05
  },
  "modular": {
    "speed": 96.0,
    "strength": 8192.0,
    "burn_rate": 0.05
  },
  "huge": {
    "speed": 224.0,
    "strength": 16384.0,
    "burn_rate": 0.05
  },
  "sound_pitch": 0.9,
  "burner_multiplier": 0.6
}
```

`sound_pitch` property contains the pitch of the sound made by engines ( versions: `1.3.3+` )

**versions** `1.2e` - `1.3.2`:
```json
{
  "fluid": "#forge:diesel",
  "sound_speed": 1,
  "normal": {
    "speed": 96.0,
    "strength": 2048.0,
    "burn_rate": 2
  },
  "modular": {
    "speed": 96.0,
    "strength": 3072.0,
    "burn_rate": 2
  },
  "huge": {
    "speed": 128.0,
    "strength": 4096.0,
    "burn_rate": 2
  }
  "burner_multiplier": 0.6
}
```
`fluid` property contains the tag of a fluid ( starting with '#' example: `#forge:gasoline` ) or a fluid ( example: `minecraft:lava` )

`sound_speed` property contains the numbers of tick between the piston sounds ( versions `1.2e` - `1.3.2` )

`normal` property contains the fuel stats for a normal diesel engine

`speed` property contains the speed for an engine for this fuel type

`strength` property contains the stress capacity for an engine for this fuel type

`burn_rate` property contains the burn rate for an engine for this fuel type in `mB/s` ( versions `1.2e` - `1.3.2` ) or `mB/t` ( versions `1.3.3+` )

`modular` property contains the fuel stats for a modular diesel engine

`huge` property contains the fuel stats for a huge diesel engine

`burner_multiplier` property contains the strength of this fuel used in a burner (`0` - doesn't work in a burner, `1` - normal strength, `>1` - stronger  than normal)

### Adding Custom Lighter Skins

There are already some skins in the base mod, but you can add a skin in these few steps.

**1. Create a texture pack**

**2. Create ` lighter_skins.json ` in your namespace ( example: assets/examplepack/lighter_skins.json )**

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

### Customizing Pumpjack Outputs And Blocks
Configure pumpjack output fluid by giving the fluid the `createdieselgenerators:pumpjack_output` Biomes can be denied from having oil by the `createdieselgenerators:deny_oil_biomes` tag or have an increased amount of oil by the `createdieselgenerators:oil_biomes` tag. There are even more things to configure in the config.