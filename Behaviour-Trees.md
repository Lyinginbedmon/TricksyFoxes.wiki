Behaviours trees are a popular AI architecture that has been utilised in numerous video games over the years. In [Tricksy Foxes](https://github.com/Lyinginbedmon/TricksyFoxes/wiki), they are the origin of the "Tricksy" aspect which the mod is built around, allowing enlightened mobs to be taught to perform various tasks as needed.
![An example behaviour tree](https://github.com/Lyinginbedmon/TricksyFoxes/assets/7865059/562c87b6-69c0-42b7-851d-63c865c71b33)
_An earlier view of the behaviour tree during development_

Trees are built from a variety of interconnected nodes. Each node performs a specific function, and taken as a whole they provide a flexible and dynamic AI system. The nodes available, and their associated variants, to enlightened mobs are explained below. Many nodes additionally accept input values derived from one or more [whiteboards](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Whiteboards), depending on their exact variant, allowing them to alter their function according to context.

# The Basics
Nodes are objects of a certain type and subtype that perform a calculation and return a result, with the type defining the greater function of the node and the subtype determining its more precise operation. The result can be success, failure, or "running" (if a calculation needs more time to finish). Depending on their subtype, nodes may have one or more input variables. Some of these are mandatory and the node will fail if they are not provided, but others are optional (indicated in italic) and can be specified but otherwise default to certain predefined values.

The calculation can be based on the result of a descendant node (as with most decorator and control flow nodes), on a specific circumstantial condition (as with all condition nodes), or on an ingame action (as with leaf nodes). Nodes can only have one parent node and may have many child nodes (with the exception of condition and leaf nodes, which cannot).

Every tick, the behaviour tree updates by following the path laid out through the nodes based on their result. If a node returns failure, the path generally continues until another node returns a different result, but this is subject to how the tree is structured.

# The Editor
As behaviour trees are complex objects consisting of discrete individual nodes each with their own functions and input variables, version 2.0 introduces a [thorough dedicated editor system](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/The-Editor) for manipulating them.

# Node Types
* [Control Flow](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Behaviour-Trees#control-flow)
* [Leaf](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Behaviour-Trees#leaf)
* [Condition](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Behaviour-Trees#condition)
* [Decorator](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Behaviour-Trees#decorator)

# Control Flow
As the name may imply, these nodes control how activity flows through the tree. In other systems they are referred to generically as "selector" or "fallback" nodes.
* ## Sequential
This variant will proceed through its child nodes one after another, until either all of them have succeeded or one has failed. This represents the majority of automation needs.
* ## Selector
This variant will identify the first viable child node it has and continue executing it until it returns an end state (either success or failure). This allows the behaviour tree to examine different possible courses of action.
* ## Reactive
This variant will execute all of its child nodes simultaneously until any of them fail or all of them return success. This is most useful for performing a behaviour only as long as a certain condition is valid, or for combining multiple conditions together.

# Leaf
Leaf nodes perform an action, typically something simple like dropping a held item or sleeping, and never have child nodes. They are akin to the leaves on the branches of a tree, and are also known as "action" nodes.

There are many leaf node variants available, [see their page](https://github.com/Lyinginbedmon/TricksyFoxes/wiki/Leaf-Nodes) for further details.

# Condition
These nodes perform a simple check and return success or failure. These nodes allow the mob to adjust its behaviour according to its circumstances, such as by sleeping only when its health is sufficiently low.

# Decorator
Decorator nodes always have a single child node and either alter their own result based on the result of the child or alter the behaviour of the child node in some fashion.
* ## Inverter
This decorator always returns the opposite value of the child node, either success when it fails or failure when it succeeds. If the child node returns that it is still running, the inverter does as well. This is particularly useful to reverse the output of a condition, allowing the mob to react when a condition _isn't_ met.
* ## Force Failure
The only end state this node will only ever return is failure, regardless the actual state returned by its child node. An example of usage would be to ensure a selector runs a momentary action (such as cycling a list value or setting an attack target) without ending the present tick.
* ## Force Success
Similar to the Always Failure decorator, this node will only return success, excepting their child node is running. This can be useful if you want a sequence to continue regardless of whether or not an action was successful.
* ## Delay
> **Inputs**: The number of seconds to delay (default: 1)

A delay node will wait a certain number of seconds before executing the child node as normal. This is useful if the mob needs to wait for a period inbetween actions, such as to wait for a furnace to smelt something or to flip a lever to close a sluggish redstone door after opening it.
* ## Repeat
> **Inputs**: The number of times to repeat (default: 4)

This decorator will return running until its child node has been run a certain number of times or returns failure. An example usage might be to drain up to N items from a container at a time.
* ## Retry
> **Inputs**: The number of times to retry (default: 4)

Similar to Repeat, this node will repeatedly run its child node until either a certain number of attempts have been made or it returns success.