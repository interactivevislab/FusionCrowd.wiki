The standard way to interact with dll on Windows is through exportable c-style API. Fusion crowd implementation of this approach can be found in `<project_root>/Export`. 

![](https://raw.githubusercontent.com/itmo-escience/FusionCrowd/master/Documentation/Export_1.png)

For usage examples go here: [TestFusionCrowd](https://github.com/itmo-escience/FusionCrowd/wiki/TestFusionCrowd) 


## Architecture
In order to provide external app with range of abilities to control the simulation and hide library internals, facade pattern is used. 

The most important file here is `Export/Export.h` which contains main definitions. Most simulation internals are hidden behind `ISimulatorFacade`, through which one can control the simulation. Agent data is exported from the dll boundaries using objects of `AgentInfo` type. There also is custom template array-like collection in `Export/FCArray.h`, which can be transferred across dll-boundaries `FCArray<T>`.

Facade implementation can be found in `Export/Export.cpp`.


## Simulator Builder
The purpose of `ISimulatorBuilder` is to provide user with convenient way to configure Simulator without touching it directly and help avoiding invalid configurations.

As internal dll classes are meant to be instantiated inside dll boundaries, so there is no public `ISimulatorFacade` constructor. In addition, we don’t want library user to end up with non-functional simulator (for example, without properly configured [Navigation System](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System)). To avoid that, builder pattern is used.

So, to get instance of `ISimulatorFacade`, user needs to build it with `ISimulatorBuilder`. Builder provides convenient ways to add various components (different models, navigation systems) to the simulation. The builder itself is implemented by `BuilderImpl` in `Export/Export.cpp` and can be obtained using `BuildSimulator()` method. Usage examples can be found at [TestFusionCrowd](https://github.com/itmo-escience/FusionCrowd/wiki/TestFusionCrowd).


## Simulator Facade
`ISimulatorFacade` is a facade to internal [Simulator](https://github.com/itmo-escience/FusionCrowd/wiki/Simulator) and provides needed methods to control the simulation. 


## External Strategy