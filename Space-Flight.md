You’ll need to attach a capability that implements `ISpaceFlight` to whatever entity you want to allow outer space travel.  This can be a vehicle, such as a spaceship, or it can be attached directly to the player as well.

First, you’ll either need to use the default implementation, `SpaceVehicleFlightHandler`, or write your own capability implementation of `ISpaceFlight`.  

Then attach it to the desired entity.  This now allows the entity and all associated entities (i.e. passengers) to travel to and from outer space.