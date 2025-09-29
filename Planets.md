# Dimension

Now that you have a galaxy, it’s time to populate it with planets.

First up, create a dimension for your planet.

And create a code reference to your dimension:

	public static final ResourceKey<Level> EXAMPLE_DIMENSION = ResourceKey.create(Registry.DIMENSION_REGISTRY, new ResourceLocation(YOURMODID, “example_dimension"));

Lastly, don't forget to add your dimension and its name to your lang file.

# Planet Object

Much like with galaxies, its time to create a registry and add your planet to it.

Create a deferred register:

	public static final DeferredRegister<Planet> PLANETS = DeferredRegister.create(Planets.PLANETS.getRegistryName(), YOURMODID);

And create your registry object:

	public static final RegistryObject<Planet> EXAMPLE_PLANET = PLANETS.register(“example_planet", () -> new Planet(YOURDIMENSION, YOURGALAXY));

You can also include `disableCooldowns()` here to override the cooldown setting set by the galaxy, if desired.

Don’t forget to register the registry.

# Planet Data

Create a json file under `data/yourmodid/celestial/planet`.  This should be the name of your planet.

All values here are optional and can be skipped to not add the specified feature.

Your file should look something like:

	{
		"gravity": "celestiallib:GRAVITY",
		"locked": {
			"unlock_advancement": "MODID:ADVANCEMENT"
		},
		"light_speed_travel": {
			"base_cost": {
				"item": "MODID:ITEM",
				"count": YOURVALUEHERE
			},
			"cost_multiplier": YOURVALUEHERE,
			"locked": {
				"hidden": YOURVALUEHERE,
				"unlock_advancement": "MODID:ADVANCEMENT"
			}
  		}
	}

Gravity applies a gravity effect to the planet.  The provided ones are `celestiallib:low_gravity`, `celestiallib:high_gravity`, and `celestiallib:extra_low_gravity`, or you can create your own instance of `GravityEffect`.  Skipping this line will result in the planet having standard, vanilla gravity.

`locked` will set a planet to be _travel locked_.  This means regular travel, via space flight (see above) will not be allowed until a player has gotten the specified advancement. In general, this tends to go against Minecraft's open world play style, however in the case of modpacks that wish to provide a more structured approach, it could be useful.

`light_speed_travel` customizes light speed travel options.  `base_cost` sets a cost for using light speed travel to get to a planet.  

`cost_multiplier` will increase the base cost amount based off of distance.  This can be a value between 0 and 2048.  This number is specifically setting how many chunks of distance it takes to double the base cost. So the smaller this number, the faster the cost adds up.  Skip this line or set it to 0 to always keep the cost at the base cost.

This second `locked` will set a planet to _light speed locked_, so light speed travel is unavailable until a specific advancement is gotten, but regular travel is unaffected by this.  Much like in galaxy data, `hidden` sets it be hidden from the menu until its unlocked, and `unlock_advancement` points to an advancement to unlock the planet.

All of these can be skipped or are optional, within reason.  (Don’t lock a planet and forget to set the unlock advancement, and setting the cost_multiplier does nothing if you don’t set the base_cost, and etc.)

For datagen, use `PlanetDataProvider` and `PlanetData.builder()` if desired.

# Planet Structure

Now it’s time to actually generate a structure in space and associate it with your planet!

First up, you’ll want to create a structure.  For the most part, do this as you would any other structure, except the `configured_structure_feature` file should look like this:

	{
		"type": "celestiallib:planet",
		"config": {
			"start_pool": "YOURMODID:STARTPOOL",
			"size": 2,
			“x": YOURVALUEHERE,
			"z": YOURVALUEHERE,
			"galaxy": "MODID:YOURGALAXY"
			},
		"biomes": “#YOURMODID:YOURBIOMETAG",
		"adapt_noise": false,
		"spawn_overrides": {}
	}

This step is important!  Do not modify the `type` value!  Set your start pool and biome tag as you would otherwise.

`x` and `z` will set the actual coordinates of where your planet spawns.  Specifically, these values are multiplied by your galaxy scale (set in galaxy data, or defaulted to 10) to get the chunk coordinates of your planet.

`galaxy` should refer to the galaxy that this planet belongs in.

In your start pool, if you want to use a pre-existing structure instead of providing your own, the available options are:

	"celestiallib:large_planet"
	"celestiallib:medium_planet"
	"celestiallib:small_planet"
	"celestiallib:tiny_planet"
	"celestiallib:ringed_planet"

Each planet structure is made out of 3 blocks: a single outer layer of white stained glass, several layers of stone, and a core of deepslate, so be sure to update your processor list to change those to whatever blocks you desire.

Now that you’ve created the structure, let’s associate it with the planet.

Create a json file under `data/yourmodid/celestial/structures/planet` with the name of your planet.

	{
		"spawn_chunk_coordinates": {
			"x": YOURVALUEHERE,
			"z": YOURVALUEHERE
		},
		"blocks": [
			"MODID:BLOCKONE",
			"MODID:BLOCKTWO"
		]
	}

The `x` and `z` values here should be identical to the ones you just set in the structure file.

`blocks` should be filled with an array of all blocks that your structure is composed of.  It can be as many blocks as necessary.

This now allows travel to a planet from space.

Note: I recommend creating your structures with at least 1 or more unbreakable blocks (like bedrock or your own custom unbreakable block) so that even if a player decides to mine up most of a planet structure, travel to it via space flight is still possible.

`PlanetStructureTravelProvider` and `PlanetStructureTravel.builder` are available for datagen if desired.

# Space Travel

Now it’s time to set up travel from a planet to your galaxy.  Create another json file at `data/yourmodid/celestial/space_travel` with the name of your planet.

	"space_chunk_coordinates": {
		"x": YOURVALUEHERE,
		"z": YOURVALUEHERE
	},
	"galaxy": "MODID:YOURGALAXY"

Again, these are the same `x` and `z` values set in the previous step.

`galaxy` should be the galaxy this planet belongs in.  It should be the same as what was set above!

For datagen, use `SpaceTravelProvider` and `SpaceTravel.builder()` if desired.

# Planet Icon

Finally for adding your planet, you’ll want to create a planet icon to give it a visual in the light speed travel menu.

Create a json file under `assets/models/celestial/planet` with the name of your planet.

	{
		"texture": "YOURMODID:YOURTEXTURE",
		"size": TEXTURESIZE
	}

Just like with the galaxy icon and galaxy backgrounds (see above), this points to a texture to represent the planet, and also indicates the size of the texture.

This texture MUST be:
* a square
* a minimum of 4 pixels
* a maximum of 256 pixels

Note: based on the size of the texture and how densely-populated your galaxy is, you may want to adjust the gui scale (set through the galaxy registry).

`PlanetIconProvider` and `PlanetIcon.builder()` can be used for datagen if desired.

# Custom Sky Renderer

To create a custom sky for your planet, you’ll need to make a custom sky handler.

First, create a new class and extend `AbstractSkyHandler` and override the `render` method.  Be sure to call `super`.

Now, from here, you can add whatever you want to this method to totally customize your sky… But to help you out, there’s a handful of helper methods already set up to do a few fun things.

	renderStars
	renderVanillaSun
	renderSun
	renderMoon
	renderMilkyWay
	renderRings

Most of these are fairly self-explanatory.  Some of them have multiple method options.

Or you can write your own, and use these as examples.

# Other/Customization
## Moons
Adding a moon is identical to adding a planet with a few caveats.

First, when creating the registry object, create a new instance of `Moon()` instead of `Planet()`. You will need to pass in what planet the moon is associated with.

Second, ideally add the moon structure using the same structure file as the planet, instead of creating an additional structure.  This means the `x`/`z` values for the moon will be the same as the planet.  Depending on the size of the structure, you may need to make use of jigsaw blocks.  Be sure to adjust the size under config in your `configured_structure_feature` file to match how many layers deep your jigsaw is!

Third, make sure the moon structure is made of distinct blocks from the planet.  I.e. if the planet structure is made of stone and deepslate, perhaps the moon structure should be made of cobblestone or sandstone instead.  Remember that these blocks only need to represent the planet/moon and do not need to be exactly what the dimension is made of!  If you do not have distinct blocks, attempting to travel to the moon from space may result in you traveling to the planet instead!

Note that moons do not show up in the light speed travel menu, and do _not_ require a planet icon file.

## Biome Tags
If your planet’s biomes are set to cold temperatures, but the precipitation is supposed to be none, add the biomes to the tag `#celestiallib:no_snow_biomes`.  Otherwise, even if snow isn’t falling from the sky, snow blocks will still accumulate on the surface!

## Overworld
Creating a planet for the Overworld is exactly the same as creating a planet for a custom dimension.  Just be sure to pass in `Level.OVERWORLD` for the `ResourceKey<Level>` (the dimension) when creating the Planet.

If multiple planets are associated with the Overworld (in the case of multi-galaxy mods, or modpacks that include multiple CelestialLib-based mods), a “default” galaxy can be set for travel from the Overworld via the CelestialLib config, or if no default is set, traveling from the Overworld will automatically open the light speed travel menu.