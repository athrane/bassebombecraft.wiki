# Introduction
This pages documents the rendering code in the mod.

# Rendering operators
The set of operators in the package `bassebombecraft.client.operator.rendering` implements the rendering primitives which should be (re)used for rendering in the mod.

## InitColor2
The operator creates an color interpolated between two colors.
The color is stored as a `Vector4f` in the ports.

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

## RenderLine2
The operator renders a line.
A vector array is read from ports during execution. The first vector is interpreted as the start of the line. Every subsequent entity is interpreted as a line vertex.

## RenderLineWithDynamicColor2
The operator renders a line with dynamic color.
A vector array is read from ports during execution. The first vector is interpreted as the start of the line. Every subsequent entity is interpreted as a line vertex.

## RenderMultiLineTextBillboard2
The operator renders a text billboard wit multiple lines of text.
Supports rendering of billboard text in the renderer instances handling processing the `RenderWorldLastEvent`.

## RenderTextBillboard2 
The operator renders a text billboard.
Supports rendering of billboard text in the renderer instances handling processing the `RenderWorldLastEvent`.

## RenderWireframeBoundingBox2
The operator renders a wire frame bounding box.

## RenderItemStack2 
The operator renders an ItemStack.
Supports rendering of items in the renderer instances handling processing the `RenderGameOverlayEvent`.

### Ports
The operator requires these input ports:

* Function to get item stack.
* Function to get `RenderGameOverlayEvent`.
* Function Function to get text anchor .

## RenderOverlayText2 
The operator renders overlay text .
Supports rendering of items in the renderer instances handling processing the `RenderGameOverlayEvent`.

### Ports
The operator requires these input ports:

* Function to get message.
* Function to get `RenderGameOverlayEvent`.
* Function Function to get text anchor .

## CalculateRightBottomTextAnchor 
The operator calculates the text position at right bottom of the screen based on the screen resolution and the length of the text.
Supports calculation in the renderer instances handling processing the `RenderGameOverlayEvent`.

### Ports
The operator requires these input ports:
* Function to get message (to calculate message length from).
* Function to get `RenderGameOverlayEvent`.

The operator requires these output ports:
* Function to set calculated text anchor. The text anchor is stored as a `Vector2f` in the ports.

# Renderers
The set of renderer classes in the package `bassebombecraft.client.event.rendering` implements the renderer for items and effects.

# Rendering graphical effects
`bassebombecraft.client.event.rendering.effect` 

# Rendering particles
`bassebombecraft.client.event.rendering.particle` 

# Rendering types
`bassebombecraft.client.rendering.rendertype` 



