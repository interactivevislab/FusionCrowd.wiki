# FusionCrowd

FusionCrowd is a library for multi-agent pedestrian and transport simulations.

## High-level architecture

On a high level, library consists of 6 main components:
- [Simulator](https://github.com/itmo-escience/FusionCrowd/wiki/Simulator)
- [Navigation System](https://github.com/itmo-escience/FusionCrowd/wiki/Navigation-System)
- [Strategy Components](https://github.com/itmo-escience/FusionCrowd/wiki/Strategy-Components)
- [Tactic Components](https://github.com/itmo-escience/FusionCrowd/wiki/Tactic-Components)
- [Operational Components](https://github.com/itmo-escience/FusionCrowd/wiki/Operational-Components)
- [Export](https://github.com/itmo-escience/FusionCrowd/wiki/Export)

![](blob:https://ivlitmo.atlassian.net/bd6fa12a-b68f-453c-a3c9-6c322936786c#media-blob-url=true&id=02a2c086-8d0a-444b-b314-69ada74b8113&contextId=37289985&collection=contentId-37289985)

Simulator controls the [simulation loop](https://github.com/itmo-escience/FusionCrowd/wiki/Fusion-Crowd#simulation-loop) and routes the control flow across components.

## Solution structure
https://github.com/itmo-escience/FusionCrowd

This solution requires Windows SDK 10.0.17763.0 and Visual Studio 2017 or later.

Solution consists of three main projects:
- [FusionCrowd](https://github.com/itmo-escience/FusionCrowd/wiki/Fusion-Crowd)  – this is the library itself
- [TestFusionCrowd](https://github.com/itmo-escience/FusionCrowd/wiki/TestFusionCrowd)  – this project contains examples with some simple infrastructure for running them.
- UnitTest – an attempt to test the library, contains a few tests using Microsoft Unit Testing Framework for C++

There also are two projects (FusionCrowdClient and FusionCrowdServer) in abandoned state.