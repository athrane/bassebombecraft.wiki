
# Core

## Operators and ports

## Usage of functions to access to ports

# Usage in items

## Books

### GenericRightClickedBook2
Generic book implementation for execution of embedded operator implementing the `Operator2` interface.
The operator is applied when the item is right clicked.

#### Ports
The used ports is reused for the duration of the item and updated for all invocations of the operator.
The ports is updated with the world and the invoker entity when the item is right clicked.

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
Implementation of the {@linkplain RightClickedItemAction} interface which
executes operators as action.

#### Ports
The used ports is reused (and thus updated) for all invocations of the operators.

### GenericBlockSpiralFillMist
Implementation of the `RightClickedItemAction` which creates an expanding spiral (mist) with a custom effect when the mist passes a block.
The effect is implemented by the configured strategy `BlockMistActionStrategy`.

#### Ports
TODO:

## Projectiles

### OperatorEggProjectile2
Generic projectile implementation which executes embedded operator implementing the `Operator2` interface.

#### Ports
The ports is created when the projectile is created.

## Jobs

### ExecuteOperatorAsJob2

Implementation of the `Job` interface which executes operators as job on each update.

#### Ports
The used ports is reused (and thus updated) for all invocations of the operators.

