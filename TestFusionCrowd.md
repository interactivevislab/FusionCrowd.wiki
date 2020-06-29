This project provides convenient way to run different simulations and test models, library modifications, etc.

## Framework
For benchmarking, testing and other purposes (lets call those test cases) one can use a simple framework for simulation configuration, running and saving results. 

To implement new test case it is necessary to create class extending abstract `ITestCase` which can be found in `<project_dir>/TestCases`. `ITestCase` constructor accepts number of agents, simulation length in steps, and flags indicating if it should write down time measurements and full trajectories for each agent when simulation ends.

After that, new test case have to be added to the list of cases to run in `TestFusionCrowd.cpp`.

All simulations results will be written to the `<project_dir>/Runs`. This folder is marked as ignored in .gitignore and won’t be commited to the repository.

At the end of the simulation, framework may write up to two files. 
- Measured time of each step:

`<project_dir>/Runs/<date_today>/<start_time>_<testcase_name>_step_times_microsec.csv`

- Spatial information of each agent on each step (pos, orient)

`<project_dir>/Runs/<date_today>/<start_time>_<testcase_name>_trajs.csv`

## Python utilities

## Examples

### New ITestCase implementation
This example shows how to create a simple simulation with one agent.

**TestCases/MyTestCase.h**

    #pragma once
    #include "TestCases/ITestCase.h"
    namespace TestFusionCrowd
    {
    	class MyTestCase : public ITestCase
    	{
    	public:
    		TshapedFancyTestCase();
    		void Pre() override;
    		std::string GetName() const override { return "MyTestCase"; };
    	};
    }
**TestCases/MyTestCase.cpp**

    #include "pch.h"
    #include "MyTestCase.h"
    using namespace FusionCrowd;
    namespace TestFusionCrowd
    {
      MyTestCase::MyTestCase() : ITestCase(1, 100, writeTraj)
      { }
      void MyTestCase::Pre()
      {
        std::shared_ptr<ISimulatorBuilder> builder(BuildSimulator(), BuilderDeleter);
        builder
          ->WithNavMesh("Resources/square.nav")
          ->WithOp(ComponentIds::ORCA_ID);
        _sim = std::shared_ptr<FusionCrowd::ISimulatorFacade>(builder->Build(), SimulatorFacadeDeleter);    
        size_t id = _sim->AddAgent(0.f, 0.f, ComponentIds::NAVMESH_ID, ComponentIds::NO_COMPONENT);
        _sim->SetAgentGoal(id, Point { 10.f, 10.f } );
      }
    }
**TestFusionCrowd.cpp**

    ...
    #include "TestCases/MyTestCase.h"
    ...
    
    int main()
    {
      std::vector<std::shared_ptr<ITestCase>> cases =
      {
        ...
        std::shared_ptr<ITestCase>((ITestCase*) new MyTestCase(<params>)),
      };
    }
That is it, you are set to go. Press that green triangle button in visual studio and watch!