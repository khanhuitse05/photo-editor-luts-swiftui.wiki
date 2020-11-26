# DrawnPathInRect

``` swift
public struct DrawnPathInRect: GraphicsDrawing, Equatable
```

## Inheritance

`Equatable`, [`GraphicsDrawing`](./GraphicsDrawing)

## Initializers

### `init(path:in:)`

``` swift
public init(path: DrawnPath, in rect: CGRect)
```

## Properties

### `inRect`

``` swift
let inRect: CGRect
```

### `path`

``` swift
let path: DrawnPath
```

## Methods

### `draw(in:canvasSize:)`

``` swift
public func draw(in context: CGContext, canvasSize: CGSize)
```
