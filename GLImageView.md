# GLImageView

``` swift
public class GLImageView: GLKView, HardwareImageViewType
```

## Inheritance

`GLKView`, [`HardwareImageViewType`](./HardwareImageViewType)

## Initializers

### `init(frame:)`

``` swift
public override convenience init(frame: CGRect)
```

### `init(frame:context:)`

``` swift
public override init(frame: CGRect, context eaglContext: EAGLContext)
```

### `init(coder:)`

``` swift
public required init(coder aDecoder: NSCoder)
```

## Properties

### `image`

``` swift
var image: CIImage?
```

## Methods

### `layoutSubviews()`

``` swift
public override func layoutSubviews()
```

### `draw(_:)`

``` swift
public override func draw(_ rect: CGRect)
```
