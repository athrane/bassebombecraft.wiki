
# Introduction

## Operators and ports

### An operator is a function
An operator implements a function and it is stateless.

### An operator uses input ports to obtain data
An operator uses a port to get a piece of data for its computation.

A port used to obtain data is called an input port.

A port is implemented as function which is invoked when the operator performs its computation.

An operator can use several (input) ports to obtain the required data for its computation.

An operator can only use (input) ports to obtain data.

### An operator uses output ports to store data
An operator is stateless but it can store a result. 

An operator uses a port to store data.

A port used to obtain data is called an output port.

### Ports contains state
A port contains state about execution.

## Implementation of operators 
An operator must implement the `Operator2` interface.
All ports are implemented by the `DefaultPorts` class which implements the `Ports` interface.

## Execution
An operator and a ports object is executed using the `Operators2` class.

## Usage of functions to access data
`Function` and `BiConsumer` function interfaces are used within an operator to access data.

Data are mainly accessed from the `Ports` object via the function but the function can access data from any object.

The function interfaces is exposed as static methods in the `DefaultPorts` class with the names `getFnGetXXX` for getter methods.

## Usage of functions to set data
`Function` and `BiConsumer` function interfaces are used within an operator to set data.

Data are mainly set in the `Ports` object but can also update any object.

The function interfaces is exposed as static methods in the `DefaultPorts` class with the names `getBcSetXXX` for setter methods.

## Don't access the ports object directly 
An operator is invoked with a `Ports` object.
The `Ports` object implement getters and setter methods.

These getter/setter methods should not be be used by operators.
These getter/setter methods should only be used by the function interfaces exposed by the `Ports` object.

An operator should only access data from a `Ports` object using function interfaces.

## Default configuration of access to ports in operators
An operator must implement two constructors.

* A constructor with an argument for each function needed by the operator to access data its required data. This is the only way an operator must access information. 
* A no-arg constructor must be implemented which implements a default set of functions to access data in the ports object. The no-arg constructor must invoke the constructor with the arguments.

Example of a constructor with arguments. The constructor defines three arguments. Two arguments for function to get data. And one function to set data:

```
public SpawnDecoy2(Function<Ports, LivingEntity> fnGetInvoker,
		Function<Ports, RayTraceResult> fnGetRayTraceResult, BiConsumer<Ports, LivingEntity> bcSetDecoy) {
	this.fnGetInvoker = fnGetInvoker;
	this.fnGetRayTraceResult = fnGetRayTraceResult;
	this.bcSetDecoy = bcSetDecoy;
}
```

Example of no-arg corresponding constructor:

```
public SpawnDecoy2() {
	this(getFnGetLivingEntity1(), getFnGetRayTraceResult1(), getBcSetLivingEntity2());
}
```

## Execute operators in a sequence
A set of operators can be chained together into a sequence which can be executed.

A sequence can be created using the `Sequence2` operator.

## Execution results
Operators can store the result of their execution in the ports.
The result can either be successful or failed.

A use case for this is an operator which implements a conditional piece of logic to determine if the prerequisites is available for execution of operators in the sequence which updates state.

## Conditional execution of operators
If an operator in a sequence updates the ports with a failed execution result then the execution of the remaining part of the sequence is skipped.

# Usage in items

## Books

### GenericRightClickedBook2
Generic book implementation for execution of embedded operator implementing the `Operator2` interface.
The operator is applied when the item is right clicked.

#### Ports
The ports is supplied as constructor argument.

The used ports is reused for the duration of the item and updated for all invocations of the operator.
When the item is right clicked the ports is updated with:
* The world 
* The invoker entity 

## Inventory items

### ExecuteOperatorOnInvoker2

Implementation of `InventoryItemActionStrategy` which executes embedded operators
Strategy is invoked when target is invoker.

#### Ports
The ports is updated with the world and the invoker entity.

### ExecuteOperatorOnTarget2

Implementation of `InventoryItemActionStrategy` which executes embedded operators.
Strategy is invoked when target isn't invoker.

#### Ports
The ports is updated with the world, the invoker entity and the target entity.

## Composite magic

### GenericCompositeLogicItem
Generic item implementation for execution of composite logic.
The logic is applied when the item is right clicked.

#### Ports
The used ports is reused for the duration of the item and updated for all invocations of the operator.
The ports is updated with the world and the player entity when the item is right clicked.

### GenericCompositeNullItem
Generic item implementation for null composite items.
The object implements no logic when the item is right clicked.
Abstract class intended to extended by sub classes.

#### Ports
TODO:

## Actions

### ExecuteOperatorAsAction2
Implementation of the `RightClickedItemAction` interface which executes operators as action.

#### Ports
The used ports is reused (and thus updated) for all invocations of the operators.

### GenericBlockSpiralFillMist
Implementation of the `RightClickedItemAction` which creates an expanding spiral (mist) with a custom effect when the mist passes a block.
The effect is implemented by the configured strategy `BlockMistActionStrategy`.

#### Ports
The ports is created each time the action is executed.
A new instance is created because it is used as an argument to execute the operator as a job using the `ExecuteOperatorAsJob2` class.

The ports is configured with:
* The world
* A counter (for the spiral offset)
* The (block) position of the invoking entity

## Projectiles

### OperatorEggProjectile2
Generic projectile implementation which executes embedded operator implementing the `Operator2` interface.

The `ShootOperatorEggProjectile2` operator implements logic to spawn the projectile.

#### Ports
The ports is created when the projectile is created.

The ports is configured with:
* The ray tracing result (from the impact event).
* The thrower entity 

## Jobs

### ExecuteOperatorAsJob2
Implementation of the `Job` interface which executes an embedded operator as a job on each update.

#### Ports
The ports is supplied as constructor argument.

The ports is reused for all invocations of the job (and thus the operator).
