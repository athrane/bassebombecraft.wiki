# Introduction
This pages documents the rendering code in the mod.

# Rendering operators
A set operators in the package `bassebombecraft.client.operator.rendering` implements the rendering primitives which should be (re)used for rendering in the mod.

## InitColor2
The operator creates an color interpolated between two colors.
The color is stored as a {@linkplain Vector4f} in the ports.

## InitContagion2
The operator creates a contagion effect

The operator reads the source from entity #1 and target from entity #2

## InitElectrocute2 
The operator creates a lightning effect. 
The positions of the lightning arc are stored as line vertexes in the ports.

The operator reads the source from entity #1 and target from entity #2.

## InitLineRenderingFromPorts2
The operator adds the source and target positions as a line vertexes in the ports.

The operator reads the source from entity #1 and target from entity #2.

## InitProjectileTrailRendering2
The operator creates a projectile trail calculated by continuously capturing the positions of entity #1 and adds new positions to create a trail of previous positions. Adds the target positions as a vector array to the ports.

The operator reads the projectile from entity #1.

## InitWildfire2
The operator creates a travelling fire effect. 
The positions of the fire arc are stored as line vertexes in the ports.

The operator reads the source from entity #1 and target from entity #2.



