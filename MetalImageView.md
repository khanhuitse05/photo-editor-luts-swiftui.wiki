# MetalImageView

<dl>
<dt><code>canImport(MetalKit) && !targetEnvironment(simulator)</code></dt>
<dd>

``` swift
open class MetalImageView: MTKView, HardwareImageViewType
```

</dd>
</dl>

## Inheritance

[`HardwareImageViewType`](./HardwareImageViewType), `MTKView`

## Initializers

### `init(frame:device:)`

<dl>
<dt><code>canImport(MetalKit) && !targetEnvironment(simulator)</code></dt>
<dd>

``` swift
public override init(frame frameRect: CGRect, device: MTLDevice?)
```

</dd>
</dl>

### `init(coder:)`

<dl>
<dt><code>canImport(MetalKit) && !targetEnvironment(simulator)</code></dt>
<dd>

``` swift
public required init(coder: NSCoder)
```

</dd>
</dl>

## Properties

### `image`

<dl>
<dt><code>canImport(MetalKit) && !targetEnvironment(simulator)</code></dt>
<dd>

``` swift
var image: CIImage?
```

</dd>
</dl>
