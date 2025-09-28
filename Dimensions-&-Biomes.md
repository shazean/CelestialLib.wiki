	
Dimensions and biomes can be entirely added via datapack, but some of it can get a bit gnarly, especially with more complex dimensions like the Overworld.  Below is not the only way to create dimensions and biomes, but simply my preferred method, plus some helper methods/classes I’ve created to make this process simpler.

# Biomes

Start with the Biome registry and DeferredRegistry: 

	public static final DeferredRegister<Biome> BIOMES = DeferredRegister.create(Registry.BIOME_REGISTRY, YOURMODID);

Next up, create a class.  This can be called something like YourDimensionBiomes.  Extend `CLibBiomeFeatures`.  

Now for each of your biome types, create a method that returns a `Biome` object—specifically call/return `CLibBiomeFeatures.biome()`.  There are 3 options for this method, depending on whether you want to control fog color and a few other things.

Inside of this method is where you add features and mob spawns.  You can look at PresetBiomeFeatures, OverworldBiomes, NetherBiomes, and EndBiomes for examples.

Important: always make sure you have features added in the exact same order for each of these methods!

Now back in your registry class, you can create a Registry Object.

	public static final RegistryObject<Biome> EXAMPLE_BIOME = BIOMES.register(“example_biome", () -> YourDimensionBiomes.exampleBiome());

Now create another class to hold your biome keys.  This class will look something like:

	public static final ResourceKey<Biome> EXAMPLE_BIOME = register(“example_biome");

	private static ResourceKey<Biome> register(String key) {
	    return ResourceKey.create(Registry.BIOME_REGISTRY, new ResourceLocation(YOURMODID, key));
	}

# Biome Builder
The biome builder is the really important part to do in code, and, I believe, the reason why a lot of 1.18 modding tutorials refuse to touch on biomes.  I’ve tried to simplify it the best I can while still giving full customization.

An oversimplified explanation of 1.18 world generation is the dimension is generated based on noise (which includes temperature, humidity, continentalness, and weirdness), and then biomes are _applied_ to the land, depending on what values they are looking for, as opposed to biomes being placed wherever and them _shaping_ the land generation.

Create a class, called something like YourDimensionBiomeBuilder, and extend `AbstractBiomeBuilder`.  (You also have the option of A`bstractSimplerBiomeBuilder` to simplify a few more options if you have fewer biomes.)

Now you have a handful of arrays to write and methods to override.  We’ll start with the arrays.

First up, you’ll want a `final ResourceKey<Biome>[][]` array called `OCEANS` which contains 2 arrays of size 5.  The first array contains deep oceans, sorted from coldest to warmest.  The second contains shallower oceans, also sorted from coldest to warmest.

For example, this is for the Overworld:

	private final ResourceKey<Biome>[][] OCEANS = new ResourceKey[][]{{Biomes.DEEP_FROZEN_OCEAN, Biomes.DEEP_COLD_OCEAN, Biomes.DEEP_OCEAN, Biomes.DEEP_LUKEWARM_OCEAN, Biomes.WARM_OCEAN}, {Biomes.FROZEN_OCEAN, Biomes.COLD_OCEAN, Biomes.OCEAN, Biomes.LUKEWARM_OCEAN, Biomes.WARM_OCEAN}};

If your planet does not contain actual ocean biomes, then these can just be whatever biomes you’d want to spawn where an ocean would have spawned if the planet had a liquid.  Remember to pass in the biome keys you created earlier, not the biome registry objects.  There can be repeat biomes in here, if desired!

Next, create another `final ResourceKey<Biome>[][]` called `MIDDLE_BIOMES`.  This should contain 5 arrays of size 5.  This is sorted first by temperature, starting with the coldest, and then by humidity, starting with the wettest.

Again, here’s the Overworld as an example:

	private final ResourceKey<Biome>[][] MIDDLE_BIOMES = new ResourceKey[][]{{Biomes.SNOWY_PLAINS, Biomes.SNOWY_PLAINS, Biomes.SNOWY_PLAINS, Biomes.SNOWY_TAIGA, Biomes.TAIGA}, {Biomes.PLAINS, Biomes.PLAINS, Biomes.FOREST, Biomes.TAIGA, Biomes.OLD_GROWTH_SPRUCE_TAIGA}, {Biomes.FLOWER_FOREST, Biomes.PLAINS, Biomes.FOREST, Biomes.BIRCH_FOREST, Biomes.DARK_FOREST}, {Biomes.SAVANNA, Biomes.SAVANNA, Biomes.FOREST, Biomes.JUNGLE, Biomes.JUNGLE}, {Biomes.DESERT, Biomes.DESERT, Biomes.DESERT, Biomes.DESERT, Biomes.DESERT}};

Now create another identical `final ResourceKey<Biome>[][]`, but this one is called `MIDDLE_BIOMES_VARIANT`.  This one is sorted the same way (temperature, then humidity).  The purpose of this method is that sometimes a biome is called from here, instead of from `MIDDLE_BIOMES`, to add a bit of variety.  This one can contain null values!

Overworld example:

	private final ResourceKey<Biome>[][] MIDDLE_BIOMES_VARIANT = new ResourceKey[][]{{Biomes.ICE_SPIKES, null, Biomes.SNOWY_TAIGA, null, null}, {null, null, null, null, Biomes.OLD_GROWTH_PINE_TAIGA}, {Biomes.SUNFLOWER_PLAINS, null, null, Biomes.OLD_GROWTH_BIRCH_FOREST, null}, {null, null, Biomes.PLAINS, Biomes.SPARSE_JUNGLE, Biomes.BAMBOO_JUNGLE}, {null, null, null, null, null}};

Next, create two more, exactly like above, but called `PLATEAU_BIOMES`, and `PLATEAU_BIOMES_VARIANT`.  Again, these are both sorted first by temperature, and then by humidity!  The variant can contain null values, but the first one can not.

Overworld example:

	private final ResourceKey<Biome>[][] PLATEAU_BIOMES = new ResourceKey[][]{{Biomes.SNOWY_PLAINS, Biomes.SNOWY_PLAINS, Biomes.SNOWY_PLAINS, Biomes.SNOWY_TAIGA, Biomes.SNOWY_TAIGA}, {Biomes.MEADOW, Biomes.MEADOW, Biomes.FOREST, Biomes.TAIGA, Biomes.OLD_GROWTH_SPRUCE_TAIGA}, {Biomes.MEADOW, Biomes.MEADOW, Biomes.MEADOW, Biomes.MEADOW, Biomes.DARK_FOREST}, {Biomes.SAVANNA_PLATEAU, Biomes.SAVANNA_PLATEAU, Biomes.FOREST, Biomes.FOREST, Biomes.JUNGLE}, {Biomes.BADLANDS, Biomes.BADLANDS, Biomes.BADLANDS, Biomes.WOODED_BADLANDS, Biomes.WOODED_BADLANDS}};
	private final ResourceKey<Biome>[][] PLATEAU_BIOMES_VARIANT = new ResourceKey[][]{{Biomes.ICE_SPIKES, null, null, null, null}, {null, null, Biomes.MEADOW, Biomes.MEADOW, Biomes.OLD_GROWTH_PINE_TAIGA}, {null, null, Biomes.FOREST, Biomes.BIRCH_FOREST, null}, {null, null, null, null, null}, {Biomes.ERODED_BADLANDS, Biomes.ERODED_BADLANDS, null, null, null}};

Now, do this one more time, but this time for `SHATTERED_BIOMES`.  This one does not need a variant.  It can contain null values.

Overworld example:

	private final ResourceKey<Biome>[][] SHATTERED_BIOMES = new ResourceKey[][]{{Biomes.WINDSWEPT_GRAVELLY_HILLS, Biomes.WINDSWEPT_GRAVELLY_HILLS, Biomes.WINDSWEPT_HILLS, Biomes.WINDSWEPT_FOREST, Biomes.WINDSWEPT_FOREST}, {Biomes.WINDSWEPT_GRAVELLY_HILLS, Biomes.WINDSWEPT_GRAVELLY_HILLS, Biomes.WINDSWEPT_HILLS, Biomes.WINDSWEPT_FOREST, Biomes.WINDSWEPT_FOREST}, {Biomes.WINDSWEPT_HILLS, Biomes.WINDSWEPT_HILLS, Biomes.WINDSWEPT_HILLS, Biomes.WINDSWEPT_FOREST, Biomes.WINDSWEPT_FOREST}, {null, null, null, null, null}, {null, null, null, null, null}};

Okay, now it’s time to override the methods.  The first few methods should just return all those arrays of arrays we created, like so:

	@Override
	public ResourceKey<Biome>[][] getOceans() {
		return OCEANS;
	}

	@Override
	public ResourceKey<Biome>[][] getMiddleBiomes() {
		return MIDDLE_BIOMES;
	}

	@Override
	public ResourceKey<Biome>[][] getMiddleBiomeVariants() {
		return MIDDLE_BIOMES_VARIANT;
	}

	@Override
	public ResourceKey<Biome>[][] getPlateauBiomes() {
		return PLATEAU_BIOMES;
	}

	@Override
	public ResourceKey<Biome>[][] getPlateauBiomeVariants() {
		return PLATEAU_BIOMES_VARIANT;
	}

	@Override
	public ResourceKey<Biome>[][] getShatteredBiomes() {
		return SHATTERED_BIOMES;
	}

Next up, override `getBeachBiomes()` and return an array (1D this time) of beach biomes, sorted by temperature (coldest to warmest).

The next few methods want a specific biome returned, so return that biome, if you have it, or a suitable alternative.  For example, if you don’t have a mushroom island biome, then return whatever island biome you desire.

Finally, you have `pickPeakBiome()`, `pickSlopeBiome()`, and `pickBadlandsBiome()`.  You can return a biome based off temp and/or humidity and weirdness.  (Alternatively, you can use `AbstractSimplerBiomeBuilder` that will return the peak and slopes based off the plateau and middle biomes, respectively.)

Next up, create another class, or you can do this where you register your dimensions, you’ll want to create the preset.  This looks something like:

	public static final MultiNoiseBiomeSource.Preset EXAMPLE_PRESET = new MultiNoiseBiomeSource.Preset(new ResourceLocation(YOURMODID, “example_preset"), (biome) -> {
    ImmutableList.Builder<Pair<Climate.ParameterPoint, Holder<Biome>>> builder = ImmutableList.builder();
    new ExampleBiomeBuilder().addBiomes((p) -> builder.add(p.mapSecond(biome::getOrCreateHolder)));
    return new Climate.ParameterList<>(builder.build());

# Noise Settings
First, extend `NoiseRouterData`, and create a `DeferredRegister` like so: 

	public static final DeferredRegister<NoiseGeneratorSettings> NOISES = DeferredRegister.create(Registry.NOISE_GENERATOR_SETTINGS_REGISTRY, YOURMODID);

Now create your registry object:

	public static final RegistryObject<NoiseGeneratorSettings> EXAMPLE_NOISE = NOISES.register(“example_noise", () -> {
		NoiseSettings noisesettings = exampleNoiseSettings();

		return new NoiseGeneratorSettings(noisesettings, 
			YOURDIMENSIONSBASEBLOCK.defaultBlockState(), YOURDIMENSIONSDEFAULTFLUID.defaultBlockState(), NoiseRouterData.overworld(noisesettings, false),
            YOURSURFACERULES, SEA_LEVEL, MOBGENERATION, AQUIFIERS_ENABLED, OREVEINS, false);
	});

	static NoiseSettings exampleNoiseSettings() {
		return NoiseSettings.create(MINY, HEIGHT, new NoiseSamplingSettings(1.0D, 1.0D, 80.0D, 160.0D),
            new NoiseSlider(-0.078125D, 2, 8), new NoiseSlider(0.1171875D, 3, 0), 1, 2, TerrainProvider.overworld(false));
	}

Sea level is, well, sea level.  If you’re intending to have a dry planet with no fluid, this number can be set to anything, and you can pass in Blocks.AIR as your fluid.

Mob generation is whether mobs are allowed to generate.  Generally this should be true.

If aquifers enabled is set to false, most caves below sea level are filled with water (or whatever fluid you set).  Depending on the Y value, sometimes they can be filled with lava instead.

Ore veins is for spawning vanilla ore veins—this spawns granite, andesite, and etc.  This can be set to false and you can still handle your own ore generation, or a mix of both, if desired.

Surface rules are what places other blocks based on certain rules.  For example, this places bedrock and deepslate across the entire overworld, or sand and sandstone in deserts.
Look at SurfaceRuleData for examples of how vanilla uses them.  The absolute minimum surface rule you need is:

	builder.add(SurfaceRules.ifTrue(SurfaceRules.verticalGradient("bedrock_floor", VerticalAnchor.bottom(), VerticalAnchor.aboveBottom(5)), SurfaceRules.state(Blocks.BEDROCK.defaultBlockState());


Now your dimension file can have:

	"settings": "YOURMODID:YOURNOISESETTINGS"

# Dimensions
The `dimension` and `dimension_type` should still be added via json.

However, if you followed the above biome builder, then your dimension `biome_source` can look something like this:

	"biome_source": {
		"preset": "YOURMODID:YOURBIOMEPRESET",
		"type": "minecraft:multi_noise"
	},

For data gen use, extend `DimensionGenProvider` and `DimensionTypeGenProvider`, and use `DimensionGen.builder()` and `DimensionTypeGen.builder()` respectively.

