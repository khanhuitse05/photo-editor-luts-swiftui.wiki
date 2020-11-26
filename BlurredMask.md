# BlurredMask

``` swift
public struct BlurredMask: GraphicsDrawing
```

## Inheritance

[`GraphicsDrawing`](./GraphicsDrawing)

## Initializers

### `init(paths:)`

``` swift
public init(paths: [DrawnPathInRect])
```

## Properties

### `paths`

``` swift
var paths: [DrawnPathInRect]
```

## Methods

### `draw(in:canvasSize:)`

``` swift
public func draw(in context: CGContext, canvasSize: CGSize)
```

### `blur(image:)`

``` swift
public static func blur(image: CIImage) -> CIImage?
```
