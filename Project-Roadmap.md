# Core C++ library

[Link to repository](https://github.com/Eurecat/BehaviorTree.CPP).

The purpose of this library is to:

- Provide a middleware independent way to create TreeNodes, in particular user defined
Actions, Conditions and Decorators.
- Provide a ready to use BR Executor that includes some extra features such
as logging, profiling and file import/export.

The code has been merged with the Michele Colledanchise's one with 
[10 pull requests](https://github.com/miccol/Behavior-Tree/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aclosed+author%3Afacontidavide+) 
peer reviewed by Michele (about 100+ commits).


### Current Status and roadmap

The code library already has these features implemented:

- Main TreeNode abstract interface is currently stable and "unit tested".
- All the main ControlNodes have been tested on real-world use cases.
- NodeParameters added as main configuration mechanism.
- Trees can be loaded at run-time using an XMl format. An allocated Tree
can be exported to XML too.
- A composable logger framework allows the monitoring/logging of the 
Tree execution. 


__TODO (version 2.0):__

- __ParallelNode__ needs much more testing with real-world applications.
- __Blackboard__ needs to be integrated into the TreeNode and the NodeParameters.
- Add __Lua__ as supported mechanism to write simple TreeNodes.
- Provide the ability to deploy user defined nodes as __[Plugins + manifest]__.


# GUI interface (Groot)

[Link to repository](https://github.com/Eurecat/Groot).

Extensive refactoring of the code written before the beginning of the ITP.
The current GUI allows:

- An __Editor Mode__ where TreeNodes can be "drag and dropped", connected, morphed
and visually arranged in a either vertical or horizontal layout.
- A real-time __Monitor Mode__ that subscribes to one of the ZMQPublisher
(one of the implemented loggers in the core library) to show the current status of the 
Tree.
- An off-line __Replay Mode__ similar to the Monitor one, but showing the transitions
saved on a log file, instead of those published in real-time.

__TODO (version 1.0):__

- The creation, from scratch, of a __SubTree__ is not currently supported.
- It must be decided how to expose the role of the Blackboard in the GUI. 
- Visualization of the XML representation in a separate window?
- Add a compact representation of PreConditions/Decorators similar to 
[Unreal Engine](https://docs.unrealengine.com/en-us/Engine/AI/BehaviorTrees/QuickStart).

# Overall Project

__TODO:__ 

- Much work is needed in terms of documentation, tutorials, learning material.
- The BT approach must be battle-tested in many scenarios to find weak points in the usability/workflow. 


