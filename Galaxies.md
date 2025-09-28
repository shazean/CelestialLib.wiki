# Dimension
Galaxies are a (generally empty) space dimension that will be filled with planet structures.  This allows travel to and from different planets.

First, create a dimension.  Create your dimension and dimension_type json files.  A provided noise setting, celestiallib:space can be used to create an empty dimension, or create your own noise settings file.

Next, it’s useful to create a reference to the dimension within code, like so:

	public static final ResourceKey<Level> EXAMPLE_DIMENSION = ResourceKey.create(Registry.DIMENSION_REGISTRY, new ResourceLocation(MODID, “example_dimension"));

Lastly, don't forget to add your dimension and its name to your lang file.

# Galaxy Object

Next, we’ll set up a galaxy registry.  This works exactly like any other registry.  

Create a DeferredRegister:

	public static final DeferredRegister<Galaxy> GALAXIES = DeferredRegister.create(Galaxies.GALAXY_REGISTRY.getRegistryName(), YOURMODIDHERE);

And then create your registry object, passing in the dimension.  

	public static final RegistryObject<Galaxy> EXAMPLE_GALAXY = GALAXIES.register(“example_galaxy", () -> new Galaxy(EXAMPLE_DIMENSION);

From here, you can also set the gui scale, enable cooldowns, set the y height, or set the gravity.

Don’t forget to register the registry, like so:

	ExampleGalaxies.GALAXIES.register(modEventBus);

# Galaxy Data

The next step is optional and mostly designed for if you plan to make use of multiple galaxies, or want to build in functionality for multi-galaxy modpacks.

Create a json file under `data/yourmodid/celestial/galaxy` with the name of your galaxy.  The json file will look something like:

	{
		"scale_ratio": YOURVALUEHERE,
		"light_speed_travel": {
			"base_cost": {
				"item": “MINECRAFT:ITEM",
 				"count": YOURVALUEHERE
			},
			"locked": {
				"hidden": false,
				"unlock_advancement": "MINECRAFT:ADVANCEMENT"
			}
		}
	}

`scale_ratio` is the scale of the galaxy dimension.  It can be any whole number above 0.  Later, when we add planets and their structures, this will be the number multiplied by the planet’s x/z values to determine their chunk position.  

If this value is not set, it defaults to 10.

`light_speed_travel` is to customize light speed travel between one galaxy to another.  `base_cost` will set a cost to use light speed travel.  It is optional.

Including `locked` will set light speed travel unavailable until a player has acquired a specific advancement, set by `unlock_advancement`.  `hidden` prevents the galaxy from being visible in the light speed travel menu until it is unlocked.

Everything in this step is optional.

Use `GalaxyDataProvider` and `GalaxyData.builder()` for data gen if desired.

# Galaxy Icon

Like galaxy data, this step is optional but recommended for multi-galaxy setups, including making your mod mod-pack friendly with other mods that make use of this library.

Create another json file under `assets/yourmodid/models/celestial/galaxy`.  Again, this should be the name of your galaxy.

	{
		"texture": "YOURMODID:YOURTEXTURE"
	}

Specifically, this should point to a 16 x 16 texture to give your galaxy an icon in the multi-galaxy light speed travel menu.

Use `GalaxyIconProvider` and `GalaxyIcon.builder()` for data gen if desired.

# Galaxy Background

Create another json file under `assets/yourmodid/models/celestial/galaxy_background`.  Again, this should be the name of your galaxy.

	{
		"texture": "YOURMODID:YOURTEXTURE",
		"size": YOURVALUEHERE
	}
 
This points to a texture of your choosing that will be used for the background image in the light speed travel menu.

This texture MUST be:
* a square
* a minimum of 210 pixels
* a maximum of 1024 pixels

Note: based on the size of the texture and how densely-populated your galaxy is, you may want to adjust the gui scale (set through the galaxy registry above).
