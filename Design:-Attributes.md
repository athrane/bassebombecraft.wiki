
# Registration of custom attributes
See the [Registration page](https://github.com/athrane/bassebombecraft/wiki/Design:-Registration) for info about registration of custom entity attributes.

Custom attributes are registered by the event handler `EntityAttributeEventHandler` consuming the `EntityAttributeModificationEvent` event.

The purpose of the `EntityAttributeModificationEvent` event is to add attributes to existing entity types.

# Accessing attributes
The class `EntityUtils` contains methods accessing and settings entity attributes.

## Using operators to access attributes
The operator `SetEntityAttribute2` supports settings the value of an existing entity attribute. 
The attribute must have been defined as an mutable attribute on an entity in order for the value assignment to work.