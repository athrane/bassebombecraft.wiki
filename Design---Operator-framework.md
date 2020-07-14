

## GenericRightClickedBook2

Generic Book implementation for execution of operators using `Operator2`.

### Ports

## GenericCompositeLogicItem

Generic item implementation for execution of composite logic.
The logic is applied when the item is right clicked.

### Ports


## ExecuteOperatorAsAction2

Implementation of the {@linkplain RightClickedItemAction} interface which
executes operators as action.

### Ports
The used ports is reused (and thus updated) for all invocations of the operators.

## OperatorEggProjectile2

Implementation of {@linkplain ProjectileItemEntity} which executes embedded operator.

### Ports


ExecuteOperatorOnInvoker2

Implementation of {@linkplain InventoryItemActionStrategy} which executes
 * embedded operators.
 * 
 * Strategy is invoked when target is invoker.
 * 
 * The ports is updated with the world and the invoker entity.

