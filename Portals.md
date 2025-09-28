Portals

Create a block class, and extend AbstractPortalBlock.  There will be 5 abstract methods that will need to be overridden.  

For the method getTeleporter, you’ll need to create a new instance of PlanetPortalTeleporter.  To do this, you’ll need a PoiType RegistryObject for the portal.

Example:

	public class ExamplePortalBlock extends AbstractPortalBlock {
   		@Override
 		public ResourceKey<Level> getLinkedDimension() {
			return ExampleDimensions.EXAMPLE_DIMENSION;
		}

		@Override
		public PlanetPortalTeleporter getTeleporter(ServerLevel serverLevel) {
			return new PlanetPortalTeleporter(serverLevel, ExamplePOIs.EXAMPLE_PORTAL.get(), ExampleBlocks.EXAMPLE_BLOCK.get(), ExampleBlocks.EXAMPLE_PORTAL_BLOCK.get(), ExampleDimensions.EXAMPLE_DIMENSION);
		}

		@Override
		public Block getPortalBlock() {
			return ExampleBlocks.EXAMPLE_PORTAL_BLOCK.get();
		}

		@Override
		public TagKey<Block> getPortalFrameBlock() {
			return ExampleBlockTags.EXAMPLE_PORTAL_FRAME_BLOCK;
		}

		@Override
		public SimpleParticleType getPortalParticle() {
			return ExampleParticles.EXAMPLE_PORTAL_PARTICLES.get();
		}
	}

