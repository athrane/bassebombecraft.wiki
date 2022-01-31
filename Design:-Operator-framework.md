
This page describes the operator framework version 2. The framework is used to implement game logic in the BasseBombeCraft mod.

# Introduction

## Operators and ports
The framework consist of two main abstractions, operators and ports.

## An operator is a function
An operator implements a function and it is stateless.

## An operator uses input ports to obtain data
An operator uses a port to get a piece of data for its computation.

A port used to obtain data is called an input port.

A port is implemented as function which is invoked when the operator is executed.

An operator can use several input ports to obtain the required data for its computation.

An operator can only use input ports to obtain data.

## An operator uses output ports to store data
An operator is stateless but it can store the result of its computation. 

An operator uses a port to store data.

A port used to store data is called an output port.

A port is implemented as function which is invoked when the operator is executed.

An operator should only use output ports to store data.

## Ports contains state
A port contains state about execution.

# Using the framework

## Operators
An operator must implement the `Operator2` interface.
The `Operator2` interface only defines a single method named `run` which is used to execute an operator:
```
public interface Operator2 {
  public Ports run(Ports ports); 
}
```

Example of an operator:
```
public class SingleLoopIncreasingCounter2 implements Operator2 {

  int max;

  public SingleLoopIncreasingCounter2(int max) {
    this.max = max;
  }

  @Override
  public Ports run(Ports ports) {
    if (ports.getCounter() < max) {
      ports.incrementCounter();
      ports.setResultAsSucces();
    } else
      ports.setResultAsFailed();

    return ports;
  }
}
```

## Ports
A ports implements the `Ports` interface.
The interface is implemented by the `DefaultPorts` class.

Furthermore a more specialized client side implementation exists.
The `Ports` interface is extended by the `ClientPorts` interface.
The purpose is to define properties which isn't supported server side from a class loading perspective, i.e. the classes aren't present in the server class path.
The `ClientPorts` interface is implemented by the `DefaultClientPorts` class.

### Ports properties

The ports defines some basic properties to support different purposes:
* Execution result 
* Counter
* Enable debugging 

#### Execution result 
A ports object contains methods for setting and getting the result state of executed operators. 
An operator can update the operator result state to signal the outcome of its execution.
The use case for this is to support conditional execution of operators in a sequence.

#### Counter
A ports object contains methods for setting and getting the value of a counter.
The counter can be updated by operators to implement counter semantics.

#### Debugging 
A ports object contains a flag for enabling debugging.
Debugging is enabled by setting the flag:
```
  Ports ports = getInstance().enableDebug();
```
Enabling debugging is an intrusive feature since it will log a lot of information about the call stack and port contents.

## Execution
An operator and a ports object is executed using the `Operators2` class:
```
  Ports ports = getInstance();
  ports.setLivingEntity1(livingEntity);
  Operators2.run(ports2, someOperator);
```
The `Operators2` class provides static methods for execution which contains error handling and reporting.

## Setting up the ports object for execution
Prior to execution the ports objects should be configured by settings properties in the ports object 
which are used as input by the operators when executed.

## Operators should not access the ports object directly 
An operator is invoked with a ports object implementing the `Ports` interface.
The `Ports` interface implement getters and setter methods.

These getter/setter methods should not be be used by operators.
These getter/setter methods should only be used by the function interfaces exposed by the `Ports` object.

An operator should only access data from a `Ports` object using function interfaces.

## Usage of functions to access data
`Function` and `BiConsumer` function interfaces are used within an operator to access data.

Data is mainly accessed from the `Ports` object via a function interface but a function can access data from any object.

The function interfaces is exposed as static methods in the `DefaultPorts` class with the names `getFnGetXXX` for getter methods.
The `DefaultPorts` class implements getter methods to all properties defines in the ports object.

When a function is used to resolve data in the `run(..)` method then the value should be checked for a `null` value. 
If the value is null then the `run(..)` method should be exited in order to avoid a null pointer exception.

Use the `Operators2.applyV(..)` function to execute the data resolving function. 
If execution of the data resolving function returns a null value then the `applyV` function will throw a `UndefinedOperatorInputException`.
Example of using `applyV`:
``` 
public class AddDamage2 implements Operator2 {

  Function<Ports, Entity> fnGetSource;
 
  public AddDamage2(Function<Ports, Entity> fnGetSource, ..) {
    this.fnGetSource = fnGetSource;
    ..
  }

  @Override
  public Ports run(Ports ports) {
    Entity source = applyV(fnGetSource, ports); 
    ..

  }
}
```

## Usage of functions to set data
`Function` and `BiConsumer` function interfaces are used within an operator to set data.

Data are mainly set in the `Ports` object but can also update any object.

The function interfaces is exposed as static methods in the `DefaultPorts` class with the names `getBcSetXXX` for setter methods.

## Default configuration of access to ports in operators
An operator must implement two constructors:

* A N-arg constructor with an argument for each function needed by the operator to access data its required data. This is the only way an operator must access information. 
* A no-arg constructor must be implemented which implements a default set of functions to access data in the ports object. The no-arg constructor must invoke the N-arg constructor with the arguments.

Example of a N-arg constructor. The constructor defines three arguments. Two arguments for functions to get data. And one function to set data:

```
public SpawnDecoy2(Function<Ports, LivingEntity> fnGetInvoker,
    Function<Ports, RayTraceResult> fnGetRayTraceResult, 
    BiConsumer<Ports, LivingEntity> bcSetDecoy) {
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

## Adding static data to operators

If an operator is using static data, then it doesn't make sense to access (i.e. read) it from the ports since it 
isn't state, but configuration.

To support this type of operator then the constructors should have parameter(s) for the static data.
Example where the particle rendering info is considered static data, thus the parameter is implemented in both constructots:
 
```
public AddParticlesFromPosAtClient2(ParticleRenderingInfo[] infos, Function<Ports, BlockPos> fnBlockPos) {
  this.infos = infos;
  this.fnBlockPos = fnBlockPos;
}

public AddParticlesFromPosAtClient2(ParticleRenderingInfo[] infos) {
  this(infos, getFnGetBlockPosition1());
}
```

## Resolve configuration value when operator is executed
In order to avoid class loading issues, resolve operator configuration values (from the `ModConfiguration` class) when the operator is executed and not in the its constructor.

Example of accessing configuration value from the `ModConfiguration` class when the operator is executed:
```
public class Electrocute2 implements Operator2 {

  @Override
  public Ports run(Ports ports) {
    int aoeRange = electrocuteAoeRange.get();
  ..
  }

}
```

A variation of this a to supply the function to access the configuration as parameter in the N-arg constructor and the 
resolve the value when the operator is executed:
```
public class AddDamage2 implements Operator2 {

  Function<Ports, Double> fnGetDamage;

  public AddDamage2(.., Function<Ports, Double> fnGetDamage) {
    ..
    this.fnGetDamage = fnGetDamage;
  }

  @Override
  public Ports run(Ports ports) {
    float damage = fnGetDamage.apply(ports).floatValue();
    .. 
  }

}

class App {
  static Function<Ports, Double> fnGetDamage = p -> electrocuteDamage.get();

  static Operator2 op = new AddDamage2(.., fnGetDamage);

  public static void main(String[] args) {
    ..
  }
}
```

## Execute operators in a sequence
A set of operators can be chained together into a sequence which can be executed.
A sequence can be created using the `Sequence2` operator:
```
static Supplier<Operator2> splOp = () -> {
  Operator2 formationOp = new RandomSingleProjectileFormation2();
  Operator2 projectileOp = new ShootCircleProjectile2();
  Operator2 modifierOp = new TagProjectileWithProjectileModifier(getFnGetEntities1(), p -> TeleportInvoker2.NAME);
  return new Sequence2(formationOp, projectileOp, modifierOp);
};
```

## Using a functional interface to setup a sequence of operators

A sequence can be implemented using a static function which creates the sequence:
```
static Supplier<Operator2> splOp = () -> {
  Operator2 formationOp = ..
  Operator2 projectileOp = new ShootCircleProjectile2();
  Operator2 modifierOp = new TagProjectileWithProjectileModifier(getFnGetEntities1(), p -> TeleportInvoker2.NAME);
  return new Sequence2(formationOp, projectileOp, modifierOp);
};
```

The sequence can be initialized into a static field to avoid re-creating the sequence every time it is invoked:
```
static final Operator2 op = splOp.get();
```

In some cases, the usage of the static sequence initializer function can cause class loading issues. 
This is the case if the operators in the sequence requires access to configuration values:
```
  static Supplier<Operator2> splDecoyOp = () -> {
    Function<Ports, LivingEntity> fnGetTarget = getFnGetLivingEntity2();
    BiConsumer<Ports, EffectInstance> bcSetEffectInstance = getBcSetEffectInstance1();
    return new Sequence2(new SpawnDecoy2(), new AddEffect2(fnGetTarget, bcSetEffectInstance,
      RECEIVE_AGGRO_EFFECT.get(), receiveAggroEffectDuration.get(), receiveAggroEffectAmplifier.get()));
  };
```

To avoid the class loading issues use the `LazyInitOp2` operator.
Define the static sequence initializer function:
```
  static Supplier<Operator2> splDecoyOp = () -> {
    Function<Ports, LivingEntity> fnGetTarget = getFnGetLivingEntity2();
    BiConsumer<Ports, EffectInstance> bcSetEffectInstance = getBcSetEffectInstance1();
    return new Sequence2(new SpawnDecoy2(), new AddEffect2(fnGetTarget, bcSetEffectInstance,
      RECEIVE_AGGRO_EFFECT.get(), receiveAggroEffectDuration.get(), receiveAggroEffectAmplifier.get()));
  };
```

Define a static field using the `LazyInitOp2` operator. In the factory method for `LazyInitOp2` operator the sequence initializer function can be referenced. But the operator will not invoke the function yet.
```
static final Operator2 decoyOp = of(splDecoyOp);
```

Use the function at runtime as any other operator. The operator will invoke the initializer function on the first invocation and create the sequence. And thus avoiding the class loader issues:
```
run(ports, decoyOp);
```

## Execution results
Operators can optionally signal the result of their execution in the ports.
The result can either be successful or failed.
A successful result can be signaled using the `setResultAsSucces()` method:
```
public class IsFrequencyIsActive2 implements Operator2 {

  @Override
  public void run(Ports ports) {
    if (getProxy().getServerFrequencyRepository().isActive(frequency))
      ports.setResultAsSucces();
    else  ports.setResultAsFailed();
  }
}
```

A use case for this is an operator which implements a conditional piece of logic to determine if the prerequisites is available for execution of operators in the sequence which updates state.

## Conditional execution of operators
If an operator in a sequence updates the ports with a failed execution result then the execution of the remaining part of the sequence is skipped.

## Remember to reset the result if the the ports is reused
If the ports is reused across invocations of a sequence of operators, then the first operator in the sequence must reset the state. The state is reset by setting it to successful, since it will enable execution of the remaining operators in the sequence (until a failed execution is reported).
Example: 

* A sequence is defined and executed continuously reusing the same ports instance. 
* The sequence consist of 3 operators OP0, OP1 and OP2.
* During execution of the sequence the operator OP1 sets the result as failed. Then execution of OP2 is skipped.
* The next time the execution of the sequence is started then `Operators.run(..)` method will execute the first operator and the skip execution due to failed result still stored in the ports from the previous execution.
* If the intention is to start execution from a fresh state then the first operator, i.e. OP0 must must reset the result by setting the result state to successful.

The result can be reset in multiple ways:

* The result can be reset by invoking `ports.setResultAsSucces()` in the first operator in the sequence.
* The result can be reset by using the operator `ResetResult2` as the first operator in the sequence.
* The result can be reset by specifying the sequence to be reset when creating the sequence. The `Sequence2` operator implements as constructor where it ca neb defined the the sequence should be reset prior to invocation.

## Embedded execution of operators within operators
An operator can implement embedded execution of other operators.
The main example of this is the `Sequence2` operator:
```
public class Sequence2 implements Operator2 {
  Operator2[] operators;

  public Sequence2(Operator2... operators) {
    this.operators = operators;
  }

  @Override
  public void run(Ports ports) {
    Operators2.run(ports, operators);
  }	
}
```
When implementing embedded execution of operators the embedding operator can depending on the semantic of the operator either 
use the ports supplied for its own invocation. Alternatively an internal ports object can be used.

The `Sequence2` and `IsNot2` operators are examples of operators which uses the ports supplied for its own invocation when executing the embedded operators.

The `TeleportMob2` and `Electrocute2` operators are examples of operators which uses an internal ports object for the execution of its embedded operators:
```
public class TeleportMob2 implements Operator2 {

  @Override
  public void run(Ports ports) {
    ..
    LivingEntity livingEntity = ..

    Ports ports2 = getInstance();
    ports2.setLivingEntity1(livingEntity);
    Operators2.run(ports2, splOp.get());
  }
}
```

# Core operators

## NullOp2
The NO-OP operator. An operator which does nothing.

### Ports
No input ports are required.
No ports are updated by the operator.

### Example
Example usage:
```
  Ports ports = getInstance();
  Operator2 op = new NullOp2();
  Operators2.run(ports, op);
```

## Sequence2
Operator which executes a list of embedded operators in sequence.

The operator implementation uses the `Operators2.run(..)` method, and if any executed operator reports an execution failure then the execution of the sequence is aborted:
```
public class Sequence2 implements Operator2 {

  @Override
  public void run(Ports ports) {
    Operators2.run(ports, operators);
  }
}
```

### Ports
No input ports are required.
The embedded operators are supplied using the constructor. 

### Example
Example usage:
```
  static Supplier<Operator2> splArrowsOp = () -> {
    Operator2 formationOp = new TrifurcatedProjectileFormation2();
    Operator2 projectileOp = new ShootArrowProjectile2();
    return new Sequence2(formationOp, projectileOp);
  };

  Ports ports = getInstance();

  // add input to ports

  Operators2.run(ports, op);
```

Example usage where the result is reset prior to execution:
```
  static Supplier<Operator2> splOp = () -> {
    .. 
    return new Sequence2(true, ..);
  };
```

## ResetResult2
Operator which resets the result state in the ports.
Useful for resetting the result state for conditional execution of operators in a sequence where the ports are reused across invocations.

### Ports
No input ports are required.
The result state in is set as successful by the operator.

## LazyInitOp2
Operator which support lazy initialization of an operator from a initializer function.

### Ports
No input ports are required.
No ports are updated by the operator.
Ports required by the lazy initialized operator must be setup and it may update the ports.

### Example
```
  static Supplier<Operator2> splDecoyOp = () -> {
    Function<Ports, LivingEntity> fnGetTarget = getFnGetLivingEntity2();
    BiConsumer<Ports, EffectInstance> bcSetEffectInstance = getBcSetEffectInstance1();
    return new Sequence2(new SpawnDecoy2(), new AddEffect2(fnGetTarget, bcSetEffectInstance,
      RECEIVE_AGGRO_EFFECT.get(), receiveAggroEffectDuration.get(), receiveAggroEffectAmplifier.get()));
  };

  static final Operator2 decoyOp = of(splDecoyOp);

  .. 

  run(ports, decoyOp);
```
# Debug operators

## LogPort2
Operator which logs the content of the ports.

### Ports
No input ports are required.
No ports are updated by the operator.

### Example
Example usage:
```
  Ports ports = getInstance();
  Operator2 op = new LogPort2("My header");
  Operators2.run(ports, op);
```

# Counter operators

## SingleLoopIncreasingCounter2
Operator which implements a counter.

The counter is increasing to and including the max value. When the max value is reached then it isn't increased further:
* If the counter hasn't reached the max value, the result port is updated as successful to support conditional execution of other sequential operators.
* If the counter has reached the max value, the result port is updated as unsuccessful.

The state of the counter is maintained in the Ports using its counter1.

### Ports
No input ports are required.
No ports are updated by the operator.

### Example
Example usage:
```
/**
 * Remove block spiral idol implementation.
 */
public class RemoveBlockSpiralIdolInventoryItem extends GenericInventoryItem {

  public static final String ITEM_NAME = RemoveBlockSpiralIdolInventoryItem.class.getSimpleName();

  static Supplier<Operator2> splOp = () -> {

    // Read configuration values
    int spiralSize = removeBlockSpiralIdolInventoryItemSpiralSize.get();
    ParticleRenderingInfo info = createInfoFromConfig(removeBlockSpiralIdolInventoryItemParticleInfo);
    int numberSpiralBlocks = (spiralSize * spiralSize);

    // ResetSpiralOnMovement2: get position from living entity #1
    Function<Ports, BlockPos> fnGetInvokerPos = p -> p.getLivingEntity1().getPosition();

    // ResetSpiralOnMovement2: get dynamic spiral center from block position #1
    Function<Ports, BlockPos> fnGetCenter = getFnGetBlockPosition1();

    // ResetSpiralOnMovement2: set get dynamic spiral center at block position #1
    BiConsumer<Ports, BlockPos> bcSetCenter = getBcSetBlockPosition1();

    // CalculateSpiralPosition2: set calculated spiral block at block position #2
    BiConsumer<Ports, BlockPos> bcSetSpiralPos = getBcSetBlockPosition2();

    // RemoveBlock2: get calculated spiral block from block position #2
    Function<Ports, BlockPos> fnGetSpiralPos = getFnGetBlockPosition2();

    // CalculateSpiralPosition2: get world from ports.
    Function<Ports, World> fnGetWorld = getFnWorld1();

    return new Sequence2(new ResetResult2(),
      new ResetSpiralOnMovement2(1, fnGetInvokerPos, fnGetCenter, bcSetCenter),
      new SingleLoopIncreasingCounter2(numberSpiralBlocks - 1),
      new CalculateSpiralPosition2(spiralSize, fnGetCenter, bcSetSpiralPos, fnGetWorld),
      new RemoveBlock2(fnGetSpiralPos, fnGetWorld), new AddParticlesFromPosAtClient2(info, fnGetSpiralPos));
  };

  public RemoveBlockSpiralIdolInventoryItem() {
    super(removeBlockSpiralIdolInventoryItem, new ExecuteOperatorOnInvoker2(getInstance(), splOp.get()));
  }
}
```

## SingleLoopIncreasingCounter2v2
Operator which implements a counter.

Behavior is identical to the `SingleLoopIncreasingCounter2` with the different that the constructor for this operator requires a function to resolve the max value.

### Example
TODO: add example

# Entity operators

## FindEntities2
Operator which finds a set of `Entity` within vicinity to a position.

The operator supports searching using filtering `Predicate` to eliminate found candidates.

### Ports
The operator requires these input ports:

* Function to get position to search from.
* Function to get world.
* Function to get predicate for entity exclusion during entity search.
* Function to get search range for entities.

The operator requires these output ports:

* Function to set the found entities in the port.

### Example
Example usage:
```
  // FindEntities2: get source position from source entity
  Function<Ports, BlockPos> fnGetSourcePos = p -> applyV(fnGetSource, p).getPosition();

  // FindEntities2: get world from source entity
  Function<Ports, World> fnGetWorld = p -> applyV(fnGetSource, p).getEntityWorld();

  // FindEntities2: get function to create exclusion predicate using the true source entity
  Function<Ports, Predicate<Entity>> fnGetPredicate = p -> hasDifferentIds(applyV(fnGetTrueSource, p));

  // FindEntities2: get search range from configuration
  Function<Ports, Integer> fnGetRange = p -> electrocuteAoeRange.get().intValue();

  Ports ports = getInstance();
  op = new FindEntities2(fnGetSourcePos, fnGetWorld, fnGetPredicate, fnGetRange, getBcSetEntities1());
  Operators2.run(ports, op);
```

## FindLivingEntities2
Operator which finds a set of `LivingEntity` within vicinity to a position.

The operator supports searching using filtering `Predicate` to eliminate found candidates.

### Ports
The operator requires these input ports:

* Function to get position to search from.
* Function to get world.
* Function to get predicate for entity exclusion during entity search.
* Function to get search range for entities.

The operator requires these output ports:

* Function to set the found entities in the port.

### Example
Example usage:
```
  // FindLivingEntities2: get source position from source entity
  Function<Ports, BlockPos> fnGetSourcePos = p -> applyV(fnGetSource, p).getPosition();

  // FindLivingEntities2: get world from source entity
  Function<Ports, World> fnGetWorld = p -> applyV(fnGetSource, p).getEntityWorld();

  // FindLivingEntities2: get function to create exclusion predicate using the true source entity
  Function<Ports, Predicate<Entity>> fnGetPredicate = p -> hasDifferentIds(applyV(fnGetTrueSource, p));

  // FindLivingEntities2: get search range from configuration
  Function<Ports, Integer> fnGetRange = p -> electrocuteAoeRange.get().intValue();

  Ports ports = getInstance();
  op = new FindEntities2(fnGetSourcePos, fnGetWorld, fnGetPredicate, fnGetRange, getBcSetLivingEntities1());
  Operators2.run(ports, op);
```

## ApplyOperatorToEntity2
Operator which applies all entity objects from the input set to embedded operator.
Each entity in the input set are applied in sequence to the operator.

Any report of failed execution by the operator is ignored.

The embedded operators are supplied using the constructor. 

### Ports
The operator requires these input ports:

* Function to get the set of entities that the operator is applied to.
* Function to set the current entity in the ports.

The `Ports` object used to invoke the operator is (also) used to invoke the embedded operator. 
An separate `Ports` instance isn't used to invoke the embedded operator.

### Example
Example usage:
```
  Ports ports = getInstance();
  Operator2 aoeOp = new AddDamage2(getFnGetEntity1(), getFnGetEntity2(), 10);
  Operator2 op = new ApplyOperatorToEntity2(getFnGetEntities1(), getBcSetEntity2(), aoeOp));
  Operators2.run(ports, op);
```

## ApplyOperatorToLivingEntity2
Operator which applies all living entity objects from the input set to embedded operator.
Each living entity in the input set are applied in sequence to the operator.

Any report of failed execution by the operator is ignored.

The embedded operators are supplied using the constructor. 

### Ports
The operator requires these input ports:

* Function to get the set of living entities that the operator is applied to.
* Function to set the current living entity in the ports.

The `Ports` object used to invoke the operator is (also) used to invoke the embedded operator. 
An separate `Ports` instance isn't used to invoke the embedded operator.

### Example
Example usage:
```
  Ports ports = getInstance();
  Operator2 aoeOp = new AddDamage2(getFnGetEntity1(), getFnGetEntity2(), 10);
  Operator2 op = new ApplyOperatorToLivingEntity2(getFnGetLivingEntities1(), getBcSetLivingEntity1(), aoeOp));
  Operators2.run(ports, op);
```

## SetEntityAttribute2
Operator which sets the value of an entity attribute.

If the attribute isn't a vanilla attribute then the attribute must be defined in the class `RegisteredAttributes` 
and it must be added to entities in the class `EntityAttributeEventHandler`.

### Ports
The operator requires these input ports:

* Function to get the entity on which the attribute is set.
* The attribute to set.
* The value to set.

### Example
Example usage:
```
  static Supplier<Operator2> splOp = () -> {
    Function<Ports, LivingEntity> fnGetTarget = getFnGetLivingEntity2();
    return new SetEntityAttribute2(fnGetTarget, RESPAWN_ATTRIBUTE.get(), MARKER_ATTRIBUTE_IS_SET);
  };
```

# Potion effect operators

## AddEffect2
Operator which adds a potion effect to entity.
The added effect is written back to the ports.

### Ports
The operator requires these input ports:

* Function to get target entity.
* Function to set effect instance.
* The effect.
* Duration of the effect
* The potion amplifier value

### Example
Example usage:
```
  static Supplier<Operator2> splDecoyOp = () -> {
    Function<Ports, LivingEntity> fnGetTarget = getFnGetLivingEntity2();
    BiConsumer<Ports, EffectInstance> bcSetEffectInstance = getBcSetEffectInstance1();
    return new Sequence2(
      new SpawnDecoy2(), 
      new AddEffect2(fnGetTarget, bcSetEffectInstance, RECEIVE_AGGRO_EFFECT.get(), receiveAggroEffectDuration.get(), receiveAggroEffectAmplifier.get()));
  };
```

## CloneEffect2
Operator which clones a potion effect to a target entity.

### Ports
The operator requires these input ports:

* Function to get target entity.
* Function to get effect instance.

### Example
Example usage:
```
static Supplier<Operator2> splAoeEffectOp2 = () -> {

  // IsEffectActive2 + AddEffect2: HACK to type cast from entity to living entity
  Function<Ports, LivingEntity> fnGetTarget = p -> (LivingEntity) applyV(getFnGetEntity2(), p);

  // AddGraphicalEffectAtClient2: get effect duration from configuration
  Function<Ports, Double> fnGetDuration = p -> contagionEffectDuration.get().doubleValue();

  return new Sequence2(
    new IsNot2(new IsEffectActive2(fnGetTarget, CONTAGION_EFFECT.get())),
    new CloneEffect2(fnGetTarget, getFnEffectInstance1()),
    new AddEffect2(fnGetTarget, getBcSetEffectInstance1(), CONTAGION_EFFECT.get(), contagionEffectDuration.get(), contagionEffectAmplifier.get()),
    new AddGraphicalEffectAtClient2(getFnGetEntity1(), getFnGetEntity2(), fnGetDuration, CONTAGION));
};
```

# Sound operators

## PlaySound2
Operator which can play a sound effect.

# Rendering operators
The list of rendering operators can be found on the page: [Rendering operators](https://github.com/athrane/bassebombecraft/wiki/Design:-Rendering#rendering-operators)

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

Implementation of `InventoryItemActionStrategy` which executes embedded operators when the stategy is executed.
The strategy is invoked when target is equal to the invoker.
The strategy id created with the operator and the ports as input.
The ports is reused across invocations.

#### Ports
The ports is updated with the world and the invoker entity.

### ExecuteOperatorOnTarget2

Implementation of `InventoryItemActionStrategy` which executes embedded operators.
The strategy is invoked when target is equal to the invoker.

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

# Reusable functions and predicates
The class `bassebombecraft.util.function.Predicates` implements reusable predicates.

## Reusable functions
The class `bassebombecraft.util.function.Functions` implements reusable functions.

### getFnCastToEntity()
The `getFnCastToEntity` function supports class cast of `LivingEntity` to `Entity`.
This support creation of functions like this:
```
Function<Ports, Entity> fnCastToEntity = getFnGetLivingEntity1().andThen(getFnCastToEntity());`
```



