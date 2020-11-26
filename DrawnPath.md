# DrawnPath

``` swift
public struct DrawnPath: GraphicsDrawing, Equatable
```

## Inheritance

`Equatable`, [`GraphicsDrawing`](./GraphicsDrawing)

## Initializers

### `init(brush:path:)`

``` swift
public init(brush: OvalBrush, path: UIBezierPath)
```

## Properties

### `brush`

``` swift
let brush: OvalBrush
```

### `bezierPath`

``` swift
let bezierPath: UIBezierPath
```

## Methods

### `draw(in:canvasSize:)`

``` swift
public func draw(in context: CGContext, canvasSize: CGSize)
```
