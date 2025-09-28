Custom armor classes can implement ISpacesuit.  The following implemented method allows the armor, or certain parts of the armor, to disable gravity effects.

Example: 

	public class ExampleArmorItem extends ArmorItem implements ISpacesuit {
		@Override
		public boolean shouldNegateGravity(MobEffect mobEffect, ItemStack 	itemStack) {
		    return return itemStack.is(ExampleItems.EXAMPLE_SPACESUIT_BOOTS.get()) && mobEffect instanceof GravityEffect gravity && gravity.isLowGravity();
		}
	}